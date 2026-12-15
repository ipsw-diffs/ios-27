## LocalAuthenticationUIService

> `/Applications/LocalAuthenticationUIService.app/LocalAuthenticationUIService`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_catlist2`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-2319.60.22.0.0
-  __TEXT.__text: 0x71a20
-  __TEXT.__auth_stubs: 0x2200
-  __TEXT.__objc_stubs: 0x7840
-  __TEXT.__objc_methlist: 0x3de8
+2319.80.15.0.0
+  __TEXT.__text: 0x7219c
+  __TEXT.__auth_stubs: 0x2220
+  __TEXT.__objc_stubs: 0x7900
+  __TEXT.__objc_methlist: 0x3e30
   __TEXT.__const: 0x35f4
   __TEXT.__objc_classname: 0x12ac
-  __TEXT.__objc_methname: 0x9f05
+  __TEXT.__objc_methname: 0x9fd5
   __TEXT.__gcc_except_tab: 0x778
   __TEXT.__cstring: 0x165e
-  __TEXT.__oslogstring: 0x1f2e
+  __TEXT.__oslogstring: 0x20fe
   __TEXT.__objc_methtype: 0x2927
   __TEXT.__swift5_typeref: 0x33c4
   __TEXT.__constg_swiftt: 0x1208

   __TEXT.__swift_as_ret: 0x8
   __TEXT.__swift_as_cont: 0x20
   __TEXT.__swift5_protos: 0x10
-  __TEXT.__unwind_info: 0x1e00
+  __TEXT.__unwind_info: 0x1e10
   __TEXT.__eh_frame: 0x5a0
   __DATA_CONST.__const: 0x36b8
   __DATA_CONST.__cfstring: 0x1000

   __DATA_CONST.__objc_protorefs: 0xd8
   __DATA_CONST.__objc_superrefs: 0xa0
   __DATA_CONST.__objc_intobj: 0x438
-  __DATA_CONST.__auth_got: 0x1110
+  __DATA_CONST.__auth_got: 0x1120
   __DATA_CONST.__got: 0xbb0
   __DATA_CONST.__auth_ptr: 0x7f8
-  __DATA.__objc_const: 0xc730
-  __DATA.__objc_selrefs: 0x2758
-  __DATA.__objc_ivar: 0x354
+  __DATA.__objc_const: 0xc760
+  __DATA.__objc_selrefs: 0x2788
+  __DATA.__objc_ivar: 0x358
   __DATA.__objc_data: 0x2510
   __DATA.__data: 0x2b40
   __DATA.__bss: 0x23c0

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 2814
-  Symbols:   8163
-  CStrings:  2465
+  Functions: 2821
+  Symbols:   8181
+  CStrings:  2478
 
Symbols:
+ -[FaceIdViewController canReleaseHardwareEvents]
+ -[PinView _layoutKeypadInBounds:]
+ -[TouchIdViewController canReleaseHardwareEvents]
+ -[TransitionViewController _releaseHardwareEventsIfPossibleForChild:]
+ -[TransitionViewController _restoreHardwareEventsIfNeeded]
+ -[TransitionViewController canReleaseHardwareEvents]
+ /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Binaries/LocalAuthenticationUI/install/TempContent/Objects/CoreAuthentication.build/LocalAuthenticationUIService.build/Objects-normal/arm64e/PasscodeContentViewControllerFullScreen-98e8fc6c91b64c51093aa471681b172e.o
+ /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Binaries/LocalAuthenticationUI/install/TempContent/Objects/CoreAuthentication.build/LocalAuthenticationUIService.build/Objects-normal/arm64e/PinViewController-83e9c9bdae510db093849f74f9bb5809.o
+ GCC_except_table108
+ GCC_except_table12
+ GCC_except_table21
+ GCC_except_table28
+ GCC_except_table39
+ GCC_except_table48
+ GCC_except_table53
+ GCC_except_table64
+ GCC_except_table90
+ _CGAffineTransformScale
+ _CGRectGetMinX
+ _OBJC_IVAR_$_TransitionViewController._hardwareEventsReleased
+ ___93-[TransitionViewController dismissRemoteUIWithIdleEndpoint:wasInvalidated:completionHandler:]_block_invoke_4
+ _objc_msgSend$_layoutKeypadInBounds:
+ _objc_msgSend$_releaseHardwareEventsIfPossibleForChild:
+ _objc_msgSend$_restoreHardwareEventsIfNeeded
+ _objc_msgSend$canReleaseHardwareEvents
+ _objc_msgSend$center
+ _objc_msgSend$setInputHardwareEventsDisabled:
- /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Binaries/LocalAuthenticationUI/install/TempContent/Objects/CoreAuthentication.build/LocalAuthenticationUIService.build/Objects-normal/arm64e/PasscodeContentViewControllerFullScreen-3f05f00e47222c02d9af8cb7c18aa1f2.o
- /Library/Caches/com.apple.xbs/<UUID>/TemporaryDirectory.<TMP>/Binaries/LocalAuthenticationUI/install/TempContent/Objects/CoreAuthentication.build/LocalAuthenticationUIService.build/Objects-normal/arm64e/PinViewController-9492db1916efe6f435547b269fabb4bc.o
- GCC_except_table106
- GCC_except_table11
- GCC_except_table38
- GCC_except_table52
- GCC_except_table63
- GCC_except_table80
- GCC_except_table88
CStrings:
+ "%{public}@ keeps hardware events because %{public}@ cannot release them"
+ "%{public}@ keeps hardware events because %{public}@ is not a remote alert scene"
+ "%{public}@ keeps hardware events because it cannot tear down, so nothing would restore them"
+ "%{public}@ keeps hardware events because it has no child controller"
+ "%{public}@ will let %{public}@ receive hardware events again because the scene stays active"
+ "%{public}@ will stop %{public}@ from receiving hardware events"
+ "_hardwareEventsReleased"
+ "_layoutKeypadInBounds:"
+ "_releaseHardwareEventsIfPossibleForChild:"
+ "_restoreHardwareEventsIfNeeded"
+ "canReleaseHardwareEvents"
+ "center"
+ "setInputHardwareEventsDisabled:"
```
