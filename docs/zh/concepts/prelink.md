# 内核预链接

预链接内核把源码构建的内核和原始 Apple kernelcache 合并。源码内核提供 UniXNU 修改的代码，原始 kernelcache 提供 Apple kext 和平台服务，源码树把这些留给 kernelcache。

## 输入

| 输入 | 来源 |
| --- | --- |
| 原生内核 | `out/<device>/<os_profile>/<config>/tree/build/xnu/ios-obj/DEVELOPMENT_ARM64_BCM2837/mach.development.bcm2837.unstripped.noctf` |
| 原始 kernelcache | IPSW `KernelCache`，或 `--kernelcache FILE` |
| 组件列表 | `[kernel.prelink] roots` |
| slide | `[kernel.prelink] slide` |
| 早期安全初始化器 | `[kernel.prelink] early_security_init` |

kernelcache 是 `KernelCache` IM4P 的 LZFSE 负载。选出 arm64 切片，并按 `kernelcache_sha256` 校验。

## 预链接步骤

`kits/XnuPrelink/emit_prelink.py`：

1. 解析原生和原始 Mach-O。
2. 读取原始 kernelcache 的 `__PRELINK_INFO`。
3. 选择 `roots` 中的组件及其导入的内核接口。
4. 把选中的组件段复制到原生内核的空合并段。
5. 重绑定引用选中组件的指针。
6. 对所有选中地址应用 slide。
7. 重写模块头和 kmod 条目。
8. 构建稀疏预链接索引。
9. 写出 `kernel.macho`。

输出保留原始组件代码不变。原生内核提供平台、CPU、存储和 defconfig 选中的设备驱动。

## 合并段

原始 kernelcache 把 kext 段放在合并范围：

| 原始段 | 原生段 |
| --- | --- |
| `__PRELINK_TEXT` | `__TEXT` |
| `__PLK_TEXT_EXEC` | `__TEXT_EXEC` |
| `__PLK_DATA_CONST` | `__DATA_CONST` |
| `__PRELINK_DATA` | `__DATA` |

预链接把每个组件段复制到对应范围。范围保留原始虚拟地址，slide 后原始代码中的指针仍然有效。

## 指针重绑定

原生内核从原始组件导入符号。预链接把每个导入解析为组件导出，并在导入位置写入 slide 后的地址。

计划记录每个绑定：

```json
{
  "bindings": [
    { "new_site": "0xfffffff007123456", "new_target": "0xfffffff004abcdef" }
  ]
}
```

报告写在输出旁边，包含组件列表、指令清单和模块入口。

## 早期安全初始化

`early_security_init` 选择一个原始安全扩展及其可执行段中的地址。预链接对地址应用 slide，并记录给内核的早期安全路径。组件在预链接元数据中必须带 `AppleSecurityExtension = true`。

## kernelcache 固定

板级文件可以固定 kernelcache：

```toml
[kernel.prelink]
kernelcache_sha256 = "..."
```

预链接拒绝不同的 kernelcache。这样原生内核与它验证过的原始组件 ABI 绑定。

## 稀疏与容量

预链接输出稀疏索引。补丁 `native-4k-bootstrap-capacity` 增加原生 4 KiB 映射的 bootstrap 页表容量。启动进度补丁在预链接路径周围加入检查点输出。

## 已复核绑定

`fileset_match.py` 用形状、字符串和调用图把原始函数与数据配对到原生内核。bring-up 还会通过阅读反汇编确认一些身份，这些是配对器无法推断的。`tools/enrich_map.py` 把已复核的身份并入配对结果，这样从新的配对结果重新输出时不会丢失：

```
tools/enrich_map.py --map kernel.map.json --native mach.release.<board>.unstripped.noctf \
    --bindings bind.json data.json --overrides got-override.json --out kernel.map.enriched.json
```

| 输入 | 内容 |
| --- | --- |
| `--bindings` | `{原始地址: 原生符号}`；配对器已经配对的地址保持不变 |
| `--overrides` | `{原始地址: 原生符号}`；即使配对器已配对，该地址也采用此绑定，因为已复核的身份优先 |

工具读取原生符号表，因此绑定会随原生内核重建而跟随。只有原生内核唯一定义该符号、且地址落在原生内核某个段内时才接受；否则运行会列出该条目并失败，不写出结果。条目按符号所在段归入 `functions` 或 `data`。

工具不验证符号是否是正确的函数。只列出有人在反汇编中确认过的身份，并在 bring-up 中记录证据。

## 未解析的引用

配对器无法配对的引用点会保留原始地址。该地址在输出中仍位于已映射的原始段内，因此槽位不会悬空；风险在语义层面。原生内核是单独编译出来的程序，不是原始内核的重定位副本，所以同一个对象在两个镜像之间可能改变形状或含义：

- 符号名相同不代表对象相同。`_open_maps` 在两个内核中都存在但函数体不同，`kalloc_type_view` 表复用同一个符号名却长度和字段含义都不同。
- C++ 静态分派数组（`…IOUserServer…dispatchArray`）是编译器产物：元素顺序和数量随编译单元而定，两个构建之间没有偏移对应关系。
- 使用方的逻辑可能改变。有一个已配对函数在原始构建中把指针与某个全局变量比较，在原生构建中改为比较对象的 metaclass，任何地址映射都无法调和。

两个镜像之间也不存在单一的地址偏移。在所有已配对的 `kalloc_type_view` 符号上，两者低位偏移编码的差值没有重复取值。

判定引用是否无害前要读使用方的代码。只有当访问它的代码使用整数字宽（`ldr w` / `str w`），或者根本不会形成该地址时，才可以安全地保留为未解析。若 `ldr x` 取出的值被解引用或继续传递，就需要正确的绑定；如果原生内核已不再维护该对象，修复应落在内核源码而不是映射表。

要透过槽位看，而不只看地址。kext 通常先加载存放目标地址的槽位，再解引用或传递该指针：

```
adrp x8, ...            ; 槽位所在页
ldr  x8, [x8, #1448]    ; 存放原始地址的槽位
ldr  w8, [x8]           ; 透过它读取一个 32 位字段
```

因此，只扫描直接构造目标地址的指令会把这些其实被数百处使用的对象误报为「没有使用方」。应按加载之后的动作分类：`ldr w` 表示整数字段，`ldr x` 表示指针追踪，传给 `bl` 的值会被被调用方当作对象。

## 报告

`emit_prelink.py` 在输出旁边写 JSON 报告：

| 字段 | 含义 |
| --- | --- |
| `components` | 包含的原始 bundle identifier |
| `kernel_interfaces` | 导出内核接口的组件 |
| `bindings` | 导入位置和 slide 后的目标 |
| `instruction_inventory` | PC 相对编码和内联数据 |
| `module_entrypoints` | slide 后的模块加载地址 |
| `early_security_initializers` | 选中的早期初始化器地址 |

## 下一步

- [构建内核](/zh/guide/build-kernel)
- [4 KiB 页表](/zh/xnu/four-k-page-tables)
- [完整性与启动策略](/zh/concepts/security)
