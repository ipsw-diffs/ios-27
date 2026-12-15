## ktrace

> `/System/Library/PrivateFrameworks/ktrace.framework/ktrace`

```diff

-706.40.6.0.0
-  __TEXT.__text: 0xc7b5c
+706.80.6.0.0
+  __TEXT.__text: 0xc7ee0
   __TEXT.__objc_methlist: 0x458
   __TEXT.__const: 0x5f52
   __TEXT.__cstring: 0x6bd4
-  __TEXT.__oslogstring: 0x576d
+  __TEXT.__oslogstring: 0x583d
   __TEXT.__gcc_except_tab: 0x1098
   __TEXT.__swift5_typeref: 0x16b4
   __TEXT.__swift5_reflstr: 0x2d11

   __TEXT.__swift5_types: 0x28c
   __TEXT.__swift5_builtin: 0x280
   __TEXT.__swift5_mpenum: 0x90
-  __TEXT.__swift5_capture: 0x374
+  __TEXT.__swift5_capture: 0x378
   __TEXT.__swift5_protos: 0xc
-  __TEXT.__unwind_info: 0x2ca0
+  __TEXT.__unwind_info: 0x2cb0
   __TEXT.__eh_frame: 0x2da4
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __AUTH_CONST.__objc_const: 0x1060
   __AUTH_CONST.__weak_auth_got: 0x28
   __AUTH_CONST.__objc_arrayobj: 0x30
-  __AUTH_CONST.__auth_got: 0x1b58
+  __AUTH_CONST.__auth_got: 0x1b60
   __AUTH.__objc_data: 0x190
   __AUTH.__data: 0x1408
   __DATA.__objc_ivar: 0x10

   - /usr/lib/swift/libswift_DarwinFoundation2.dylib
   - /usr/lib/swift/libswift_DarwinFoundation3.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 3967
-  Symbols:   3245
-  CStrings:  1441
+  Functions: 3969
+  Symbols:   3249
+  CStrings:  1444
 
Symbols:
+ GCC_except_table220
+ GCC_except_table226
+ GCC_except_table229
+ GCC_except_table238
+ GCC_except_table243
+ GCC_except_table250
+ GCC_except_table263
+ GCC_except_table270
+ GCC_except_table274
+ GCC_except_table291
+ GCC_except_table317
+ GCC_except_table329
+ GCC_except_table330
+ GCC_except_table345
+ GCC_except_table346
+ GCC_except_table352
+ GCC_except_table395
+ GCC_except_table427
+ GCC_except_table437
+ GCC_except_table463
+ GCC_except_table469
+ GCC_except_table470
+ GCC_except_table473
+ GCC_except_table478
+ GCC_except_table479
+ GCC_except_table491
+ GCC_except_table495
+ GCC_except_table499
+ GCC_except_table500
+ GCC_except_table509
+ GCC_except_table510
+ GCC_except_table516
+ ____ZL17copy_process_infoj_block_invoke
+ ___block_descriptor_60_e8_32o40o_e5_v8?0ls32l8s40l8
+ __cpus_alloc
+ __cpus_set_entry
+ _dispatch_retain
- GCC_except_table222
- GCC_except_table228
- GCC_except_table231
- GCC_except_table240
- GCC_except_table245
- GCC_except_table254
- GCC_except_table265
- GCC_except_table272
- GCC_except_table278
- GCC_except_table293
- GCC_except_table319
- GCC_except_table333
- GCC_except_table334
- GCC_except_table348
- GCC_except_table365
- GCC_except_table366
- GCC_except_table399
- GCC_except_table429
- GCC_except_table439
- GCC_except_table465
- GCC_except_table471
- GCC_except_table472
- GCC_except_table475
- GCC_except_table485
- GCC_except_table490
- GCC_except_table493
- GCC_except_table497
- GCC_except_table501
- GCC_except_table504
- GCC_except_table513
- GCC_except_table514
- GCC_except_table518
- ___block_descriptor_60_e8_32r40r48r_e5_v8?0lr32l8r40l8r48l8
CStrings:
+ "CPU map chunk is too small %zu, expected %zu for %u CPUs (%{errno}d)"
+ "CPU map entry %u has CPU ID %u, outside of %u CPUs (%{errno}d)"
+ "legacy CPU map entry %u has CPU ID %u, outside of %u CPUs (%{errno}d)"
```
