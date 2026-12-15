## libsystem_kernel.dylib

> `/usr/lib/system/libsystem_kernel.dylib`

```diff

-13432.62.1.0.0
-  __TEXT.__text: 0x35098
+13432.80.42.0.0
+  __TEXT.__text: 0x350b8
   __TEXT.__const: 0xc98
   __TEXT.__cstring: 0x5cda
   __TEXT.__unwind_info: 0x1208

   __DATA_DIRTY.__data: 0x18
   __DATA_DIRTY.__bss: 0x38
   __DATA_DIRTY.__common: 0x680
-  Functions: 1559
-  Symbols:   1729
+  Functions: 1561
+  Symbols:   1731
   CStrings:  915
 
Symbols:
+ _work_interval_instance_get_cpu_deadline
+ _work_interval_instance_set_cpu_deadline
Functions:
~ _work_interval_instance_clear : 20 -> 24
~ _work_interval_instance_finish : 128 -> 132
~ ___sfi_ctl : 56 -> 48
+ _work_interval_instance_set_cpu_deadline
+ _work_interval_instance_get_complexity
```
