# Kernel prelink

The prelinked kernel combines a kernel built from source with the original Apple kernelcache. The source kernel provides the code that UniXNU changes. The original kernelcache provides the Apple kexts and platform services, which the source tree leaves to the kernelcache.

## Inputs

| Input | Source |
| --- | --- |
| Native kernel | `out/<device>/<os_profile>/<config>/tree/build/xnu/ios-obj/DEVELOPMENT_ARM64_BCM2837/mach.development.bcm2837.unstripped.noctf` |
| Original kernelcache | IPSW `KernelCache`, or `--kernelcache FILE` |
| Component list | `[kernel.prelink] roots` |
| Slide | `[kernel.prelink] slide` |
| Early security initializer | `[kernel.prelink] early_security_init` |

The kernelcache is the LZFSE payload of the `KernelCache` IM4P. The arm64 slice is selected and checked against `kernelcache_sha256`.

## Prelink steps

`kits/XnuPrelink/emit_prelink.py` performs these steps:

1. Parse the native and original Mach-O images.
2. Read `__PRELINK_INFO` from the original kernelcache.
3. Select the components named in `roots` plus the kernel interfaces they import.
4. Copy the selected component segments into the native kernel's empty coalesced segments.
5. Rebind every pointer that references a selected component.
6. Apply the slide to every selected address.
7. Rewrite the module headers and kmod entries.
8. Build a sparse prelink index.
9. Write `kernel.macho`.

The output keeps the original component code unchanged. The native kernel supplies the platform code, the CPU code, the storage code and the device drivers selected in the defconfig.

## Coalesced segments

The original kernelcache places kext segments in coalesced ranges:

| Original segment | Native segment |
| --- | --- |
| `__PRELINK_TEXT` | `__TEXT` |
| `__PLK_TEXT_EXEC` | `__TEXT_EXEC` |
| `__PLK_DATA_CONST` | `__DATA_CONST` |
| `__PRELINK_DATA` | `__DATA` |

The prelink copies each component segment into the matching range. The ranges keep their original virtual addresses, so pointers inside the original code stay valid after the slide.

## Pointer rebinding

The native kernel imports symbols from the original components. The prelink resolves each import to the component export and writes the slid address at the import site.

The plan records every binding:

```json
{
  "bindings": [
    { "new_site": "0xfffffff007123456", "new_target": "0xfffffff004abcdef" }
  ]
}
```

The report is written next to the output. It also records the component list, the instruction inventory and the module entry points.

## Early security initialization

`early_security_init` selects an original security extension and an address in its executable segment. The prelink slides the address and records it for the kernel's early security path. The selected component must carry `AppleSecurityExtension = true` in the prelink metadata.

## Kernelcache pin

A board can pin the kernelcache:

```toml
[kernel.prelink]
kernelcache_sha256 = "..."
```

The prelink refuses a different kernelcache. This ties the native kernel to the original component ABI it was qualified against.

## Sparsity and capacity

The prelink emits a sparse index. The kernel patch `native-4k-bootstrap-capacity` increases the bootstrap page table capacity for native 4 KiB mappings. The boot progress patch adds checkpoint output around the prelink path.

## Reviewed bindings

`fileset_match.py` pairs original functions and data with the native kernel using shapes, strings and the call graph. A bring-up also establishes some identities by reading the disassembly, which the matcher cannot infer. `tools/enrich_map.py` folds those reviewed identities into a matcher payload, so re-emitting from a fresh match does not drop them:

```
tools/enrich_map.py --map kernel.map.json --native mach.release.<board>.unstripped.noctf \
    --bindings bind.json data.json --overrides got-override.json --out kernel.map.enriched.json
```

| Input | Contents |
| --- | --- |
| `--bindings` | `{original_address: native_symbol}`; an address the matcher already paired is kept as it is |
| `--overrides` | `{original_address: native_symbol}`; the address takes the binding even when the matcher paired it, because the reviewed identity is authoritative |

The tool reads the native symbol table, so a binding follows the native kernel across rebuilds. A symbol is accepted only when the native kernel defines it exactly once and its address lies in one of the native kernel's segments; otherwise the run lists the entry and fails without writing. The tool orders an entry into `functions` or `data` by the segment that holds the symbol.

The tool does not verify that a symbol is the right function. Only list an identity that someone established from disassembly, and record the evidence with the bring-up.

## Unresolved references

A site the matcher cannot pair stays bound to its original address. That address is still inside a mapped original segment in the output, so the slot does not dangle; the risk is semantic instead. The native kernel is a separately compiled program, not a relocated copy, so an object can change shape or meaning between the two images:

- A shared symbol name does not prove a shared object. `_open_maps` exists in both kernels with different bodies, and `kalloc_type_view` tables reuse the same symbol name with different lengths and field roles.
- A C++ static dispatch array (`…IOUserServer…dispatchArray`) is compiler output: element order and count follow the translation unit, and no offset maps between the two builds.
- Consumer logic can change. One paired function tests a pointer against a global in the original build and an object's metaclass in the native build, so no address mapping can reconcile the two.

No single address shift relates the images either. Across every paired `kalloc_type_view` symbol the difference between the two low-offset encodings has no repeated value.

Read the consumer before deciding a reference is benign. A site is safe to leave unresolved only when the code that reaches it performs integer-width accesses (`ldr w` / `str w`) or never forms the address at all. A `ldr x` whose result is dereferenced or passed on needs a correct binding, and if the native kernel no longer maintains the object, the fix belongs in the kernel source rather than in the map.

Look through the slot, not just at the address. Kexts usually reach a kernel object by loading the *slot* that holds its address, then dereferencing or passing that pointer:

```
adrp x8, ...            ; page of the slot
ldr  x8, [x8, #1448]    ; slot that holds the original address
ldr  w8, [x8]           ; reads a 32-bit field through it
```

A scan that only looks for instructions forming the target address directly will therefore report "no consumer" for objects that are in fact used at hundreds of sites. Classify by what happens after the load: `ldr w` is an integer field, `ldr x` is a pointer chase, and a value passed to `bl` is treated as an object by the callee.

## Report

`emit_prelink.py` writes a JSON report next to the output:

| Field | Meaning |
| --- | --- |
| `components` | Original bundle identifiers included |
| `kernel_interfaces` | Components that export kernel interfaces |
| `bindings` | Import sites and slid targets |
| `instruction_inventory` | PC-relative encodings and inline data |
| `module_entrypoints` | Module load addresses after the slide |
| `early_security_initializers` | Selected early initializer addresses |

## Next steps

- [Build the kernel](/guide/build-kernel) lists the kernel flags.
- [Four-kilobyte pages](/xnu/four-k-page-tables) explains the page size patches.
- [Integrity and boot policy](/concepts/security) explains the trust cache path.
