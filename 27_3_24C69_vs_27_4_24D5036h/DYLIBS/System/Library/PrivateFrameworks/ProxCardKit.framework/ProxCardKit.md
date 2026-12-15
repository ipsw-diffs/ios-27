## ProxCardKit

> `/System/Library/PrivateFrameworks/ProxCardKit.framework/ProxCardKit`

```diff

-2131.30.65.0.0
-  __TEXT.__text: 0x1eb14
-  __TEXT.__objc_methlist: 0x2e78
-  __TEXT.__const: 0x238
-  __TEXT.__cstring: 0x7f6
+2131.40.1.0.0
+  __TEXT.__text: 0x1f984
+  __TEXT.__objc_methlist: 0x2f50
+  __TEXT.__const: 0x248
+  __TEXT.__cstring: 0x80d
   __TEXT.__gcc_except_tab: 0xe8
-  __TEXT.__oslogstring: 0x212
+  __TEXT.__oslogstring: 0x2a0
   __TEXT.__dlopen_cstrs: 0x151
-  __TEXT.__unwind_info: 0x858
+  __TEXT.__unwind_info: 0x898
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__const: 0x320
   __DATA_CONST.__objc_classlist: 0x1a0
   __DATA_CONST.__objc_catlist: 0x10
-  __DATA_CONST.__objc_protolist: 0xc8
+  __DATA_CONST.__objc_protolist: 0xd0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x2088
+  __DATA_CONST.__objc_selrefs: 0x2110
   __DATA_CONST.__objc_superrefs: 0x188
   __DATA_CONST.__objc_arraydata: 0x20
-  __DATA_CONST.__got: 0x408
+  __DATA_CONST.__got: 0x410
   __AUTH_CONST.__const: 0xa0
-  __AUTH_CONST.__cfstring: 0x6a0
-  __AUTH_CONST.__objc_const: 0x9040
+  __AUTH_CONST.__cfstring: 0x6c0
+  __AUTH_CONST.__objc_const: 0x91a0
   __AUTH_CONST.__objc_intobj: 0x78
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_arrayobj: 0x18
   __AUTH_CONST.__auth_got: 0x0
   __AUTH.__objc_data: 0xeb0
-  __DATA.__objc_ivar: 0x3a4
-  __DATA.__data: 0x968
+  __DATA.__objc_ivar: 0x3c4
+  __DATA.__data: 0x9d0
   __DATA.__bss: 0x70
   __DATA_DIRTY.__objc_data: 0x190
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation

   - /System/Library/PrivateFrameworks/SoftLinking.framework/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 739
-  Symbols:   1775
-  CStrings:  101
+  Functions: 761
+  Symbols:   1814
+  CStrings:  104
 
Symbols:
+ -[PRXCardContainerView _updateCustomCardCenterOffset]
+ -[PRXCardContainerView _updateSceneGeometryObservation]
+ -[PRXCardContainerView customCardCenter]
+ -[PRXCardContainerView dealloc]
+ -[PRXCardContainerView didMoveToWindow]
+ -[PRXCardContainerView observeValueForKeyPath:ofObject:change:context:]
+ -[PRXCardContainerView setCustomCardCenter:]
+ -[PRXCardContainerViewController viewDidAppear:]
+ -[PRXFlowConfiguration copyWithZone:]
+ -[PRXFlowConfiguration customCardCenter]
+ -[PRXFlowConfiguration customDimmingColor]
+ -[PRXFlowConfiguration dimmingStyle]
+ -[PRXFlowConfiguration setCustomCardCenter:]
+ -[PRXFlowConfiguration setCustomDimmingColor:]
+ -[PRXFlowConfiguration setDimmingStyle:]
+ _CGPointZero
+ _CGRectGetMaxX
+ _CGRectGetMinX
+ _CGRectIntersection
+ _NSStringFromCGPoint
+ _OBJC_IVAR_$_PRXCardContainerView._customCardCenter
+ _OBJC_IVAR_$_PRXCardContainerView._horizontalCenterConstraint
+ _OBJC_IVAR_$_PRXCardContainerView._isCentered
+ _OBJC_IVAR_$_PRXCardContainerView._observedWindowScene
+ _OBJC_IVAR_$_PRXCardContainerView._verticalCenterConstraint
+ _OBJC_IVAR_$_PRXFlowConfiguration._customCardCenter
+ _OBJC_IVAR_$_PRXFlowConfiguration._customDimmingColor
+ _OBJC_IVAR_$_PRXFlowConfiguration._dimmingStyle
+ _OUTLINED_FUNCTION_1
+ _PRXCardClampedCenter
+ _PRXCardContainerViewSceneGeometryContext
+ _PRXCardInterfacePointForFixedPoint
+ __OBJC_$_PROTOCOL_INSTANCE_METHODS_NSCopying
+ __OBJC_$_PROTOCOL_METHOD_TYPES_NSCopying
+ __OBJC_CLASS_PROTOCOLS_$_PRXFlowConfiguration
+ __OBJC_LABEL_PROTOCOL_$_NSCopying
+ __OBJC_PROTOCOL_$_NSCopying
+ ___85-[PRXCardContainerViewController viewWillTransitionToSize:withTransitionCoordinator:]_block_invoke
+ ___85-[PRXCardContainerViewController viewWillTransitionToSize:withTransitionCoordinator:]_block_invoke_2
CStrings:
+ "Custom card center: fixed %@ in fixed screen %@, orientation %ld -> interface %@, offset %@"
+ "Scene geometry changed, interface orientation %ld"
+ "effectiveGeometry"
+ "\xf0\xf0A"
- "\xf0\xf1"
```
