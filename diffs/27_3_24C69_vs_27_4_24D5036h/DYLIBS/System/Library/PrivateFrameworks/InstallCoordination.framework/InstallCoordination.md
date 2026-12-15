## InstallCoordination

> `/System/Library/PrivateFrameworks/InstallCoordination.framework/InstallCoordination`

```diff

-849.60.11.0.0
-  __TEXT.__text: 0x70a60
-  __TEXT.__objc_methlist: 0x4d20
-  __TEXT.__const: 0x100
-  __TEXT.__cstring: 0x10b10
-  __TEXT.__oslogstring: 0x89f4
-  __TEXT.__gcc_except_tab: 0x1fc4
+849.80.6.0.0
+  __TEXT.__text: 0x70c94
+  __TEXT.__objc_methlist: 0x4d50
+  __TEXT.__const: 0x108
+  __TEXT.__cstring: 0x10afb
+  __TEXT.__oslogstring: 0x8a04
+  __TEXT.__gcc_except_tab: 0x1fd8
   __TEXT.__ustring: 0x4
-  __TEXT.__unwind_info: 0x1bd0
+  __TEXT.__unwind_info: 0x1be8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x18
   __DATA_CONST.__objc_protolist: 0xe8
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2540
+  __DATA_CONST.__objc_selrefs: 0x2560
   __DATA_CONST.__objc_protorefs: 0x20
   __DATA_CONST.__objc_superrefs: 0x1a8
   __DATA_CONST.__objc_arraydata: 0x120
   __DATA_CONST.__got: 0x538
   __AUTH_CONST.__const: 0x3e0
   __AUTH_CONST.__cfstring: 0x6560
-  __AUTH_CONST.__objc_const: 0xd7e8
+  __AUTH_CONST.__objc_const: 0xd818
   __AUTH_CONST.__objc_intobj: 0x330
   __AUTH_CONST.__objc_arrayobj: 0x120
   __AUTH_CONST.__auth_got: 0x608
   __AUTH.__objc_data: 0xf0
-  __DATA.__objc_ivar: 0x288
+  __DATA.__objc_ivar: 0x28c
   __DATA.__bss: 0xe0
   __DATA_DIRTY.__objc_data: 0x1540
   __DATA_DIRTY.__data: 0xb18

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 2322
-  Symbols:   3256
+  Functions: 2327
+  Symbols:   3261
   CStrings:  1951
 
Symbols:
+ -[IXManagedAppTracker _onQueue_resubscribeAfterBackoff]
+ -[IXManagedAppTracker _onQueue_resubscribe]
+ -[IXManagedAppTracker resubscribeBackoff]
+ -[IXManagedAppTracker setResubscribeBackoff:]
+ _OBJC_IVAR_$_IXManagedAppTracker._resubscribeBackoff
+ ___55-[IXManagedAppTracker _onQueue_resubscribeAfterBackoff]_block_invoke
- GCC_except_table12
CStrings:
+ "%s: Giving up on managed app events after %d failed re-subscribe attempts in a row"
+ "-[IXManagedAppTracker _onQueue_resubscribe]"
- "%s: Giving up on managed app events after %d re-subscribe attempts"
- "-[IXManagedAppTracker _onQueue_subscribeWithError:]_block_invoke"
```
