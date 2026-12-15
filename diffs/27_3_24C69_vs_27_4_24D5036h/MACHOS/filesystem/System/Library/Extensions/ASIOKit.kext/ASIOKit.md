## ASIOKit

> `/System/Library/Extensions/ASIOKit.kext/ASIOKit`

### Sections with Same Size but Changed Content

- `__DATA.__data`
- `__DATA_CONST.__mod_init_func`
- `__DATA_CONST.__mod_term_func`
- `__DATA_CONST.__const`
- `__DATA_CONST.__got`

```diff

-27.3.6.0.0
+27.4.0.0.0
   __TEXT.__cstring: 0xd2
   __TEXT.__const: 0x91d0
-  __TEXT_EXEC.__text: 0x50b48
-  __TEXT_EXEC.__auth_stubs: 0x1f0
+  __TEXT_EXEC.__text: 0x50b84
+  __TEXT_EXEC.__auth_stubs: 0x200
   __DATA.__data: 0x158
   __DATA.__common: 0x60
   __DATA_CONST.__mod_init_func: 0x10
   __DATA_CONST.__mod_term_func: 0x10
   __DATA_CONST.__const: 0x34c0
   __DATA_CONST.__kalloc_type: 0x80
-  __DATA_CONST.__auth_got: 0xf8
+  __DATA_CONST.__auth_got: 0x100
   __DATA_CONST.__got: 0x58
   Functions: 97
-  Symbols:   349
+  Symbols:   350
   CStrings:  11
 
Symbols:
+ __ZNK6IOPort18isConnectionActiveEv
Functions:
~ __ZN7ASIOKit33asiokitGetKernelInfoIOPortSignalsEP14_ASInputBufferP15_ASOutputBuffer : 412 -> 420
~ _vchs9e72gvima : 2328 -> 2324
~ sub_1f80c -> sub_1f810 : 226528 -> 226584
```
