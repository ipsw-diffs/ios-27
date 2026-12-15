## launchd

> `/sbin/launchd`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__objc_methlist`
- `__TEXT.__const`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_capture`
- `__TEXT.__dof_launchd`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`
- `__DATA.__os_assumes_log`

```diff

-3298.60.20.0.0
-  __TEXT.__text: 0x5b8d8
-  __TEXT.__auth_stubs: 0x26c0
+3298.80.15.0.0
+  __TEXT.__text: 0x5c268
+  __TEXT.__auth_stubs: 0x26d0
   __TEXT.__init_offsets: 0x4
   __TEXT.__objc_methlist: 0x20c
   __TEXT.__const: 0x4f0

   __TEXT.__swift5_fieldmd: 0x60
   __TEXT.__swift5_proto: 0x8
   __TEXT.__swift5_types: 0xc
-  __TEXT.__cstring: 0x16c58
+  __TEXT.__cstring: 0x16e88
   __TEXT.__swift5_capture: 0x14
   __TEXT.__objc_methtype: 0xf
   __TEXT.__objc_classname: 0x212
   __TEXT.__objc_methname: 0x1c
-  __TEXT.__config: 0x2a50
+  __TEXT.__config: 0x2ad6
   __TEXT.__dof_launchd: 0x67c
-  __TEXT.__unwind_info: 0x10e8
+  __TEXT.__unwind_info: 0x10f8
   __TEXT.__eh_frame: 0x210
-  __DATA_CONST.__const: 0x5ad0
+  __DATA_CONST.__const: 0x5b00
   __DATA_CONST.__objc_classlist: 0xc0
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_superrefs: 0xb0
-  __DATA_CONST.__auth_got: 0x1360
+  __DATA_CONST.__auth_got: 0x1368
   __DATA_CONST.__got: 0x208
   __DATA_CONST.__auth_ptr: 0xa0
   __DATA.__objc_const: 0xdf0

   - /usr/lib/swift/libswiftObjectiveC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
-  Functions: 1481
-  Symbols:   704
-  CStrings:  2840
+  Functions: 1490
+  Symbols:   705
+  CStrings:  2857
 
Symbols:
+ _dispatch_sync_f
CStrings:
+ "%s: non-boot task exited due to %s"
+ "%s: non-boot task posix_spawn() failed: %d: %s"
+ "%s: non-boot task spawned with PID %d"
+ "%s: non-boot task succeeded"
+ "%s: performing non-boot task"
+ "59GAB85EFG"
+ "@(#)VERSION:Darwin Bootstrapper Version 7.0.0: Fri Dec  4 20:18:27 PST 2026; root:libxpc_executables-3298.80.15~15/launchd/RELEASE_ARM64E"
+ "Darwin Bootstrapper Version 7.0.0: Fri Dec  4 20:18:27 PST 2026; root:libxpc_executables-3298.80.15~15/launchd/RELEASE_ARM64E"
+ "Unexpected domain type: %s"
+ "boot task is not a dictionary"
+ "coalition-history"
+ "coalition-info"
+ "com.apple.private.xpc.launchd.allowed-coalition-history"
+ "com.apple.private.xpc.launchd.allowed-coalition-info"
+ "com.apple.xpc.launchd.pre-reboot"
+ "executing pre-reboot tasks"
+ "failed to reap non-boot task (%s, %s)"
+ "pre-reboot task timed out"
+ "pre-reboot-manta"
+ "waiting for the pre-reboot tasks before proceeding"
- "@(#)VERSION:Darwin Bootstrapper Version 7.0.0: Sat Nov 14 19:07:11 PST 2026; root:libxpc_executables-3298.60.20~72/launchd/RELEASE_ARM64E"
- "Darwin Bootstrapper Version 7.0.0: Sat Nov 14 19:07:11 PST 2026; root:libxpc_executables-3298.60.20~72/launchd/RELEASE_ARM64E"
- "Unexpected domain type"
```
