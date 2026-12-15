## libsystem_malloc_debug.dylib

> `/System/DriverKit/usr/lib/system/libsystem_malloc_debug.dylib`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__dof_magmalloc`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__AUTH_CONST.__const`
- `__AUTH.__data`
- `__AUTH.__v_zone`

```diff

-886.60.6.0.0
-  __TEXT.__text: 0xf0810
+886.80.3.0.0
+  __TEXT.__text: 0xf0a3c
   __TEXT.__const: 0x69f
   __TEXT.__cstring: 0x30cf0
   __TEXT.__dof_magmalloc: 0x8c7
-  __TEXT.__unwind_info: 0x8f8
+  __TEXT.__unwind_info: 0x900
   __TEXT.__eh_frame: 0x48
   __TEXT.__auth_stubs: 0x790
   __DATA_CONST.__const: 0x908
Symbols:
+ _register_msl_symbols
- _register_msl_dylib
Functions:
~ __malloc_register_stack_logger : 604 -> 1160
```
