## CarAccessoryFramework

> `/System/Library/PrivateFrameworks/CarAccessoryFramework.framework/CarAccessoryFramework`

```diff

-553.14.1.0.0
-  __TEXT.__text: 0x108a90
-  __TEXT.__objc_methlist: 0x19ddc
+554.3.0.0.0
+  __TEXT.__text: 0x10933c
+  __TEXT.__objc_methlist: 0x19e7c
   __TEXT.__const: 0x1b8
-  __TEXT.__cstring: 0x8318
-  __TEXT.__oslogstring: 0x3e53
+  __TEXT.__cstring: 0x82f1
+  __TEXT.__oslogstring: 0x3e72
   __TEXT.__gcc_except_tab: 0x53c
   __TEXT.__ustring: 0x38
-  __TEXT.__unwind_info: 0x3fc0
+  __TEXT.__unwind_info: 0x3fe8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x2880
-  __DATA_CONST.__objc_classlist: 0xe50
+  __DATA_CONST.__const: 0x2898
+  __DATA_CONST.__objc_classlist: 0xe58
   __DATA_CONST.__objc_catlist: 0x40
   __DATA_CONST.__objc_protolist: 0x670
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x81e0
+  __DATA_CONST.__objc_selrefs: 0x8228
   __DATA_CONST.__objc_protorefs: 0x600
   __DATA_CONST.__objc_superrefs: 0x848
-  __DATA_CONST.__objc_arraydata: 0xc9c8
-  __DATA_CONST.__got: 0xf98
+  __DATA_CONST.__objc_arraydata: 0xca28
+  __DATA_CONST.__got: 0xfa0
   __AUTH_CONST.__const: 0xb20
-  __AUTH_CONST.__cfstring: 0xe620
-  __AUTH_CONST.__objc_const: 0x550d0
+  __AUTH_CONST.__cfstring: 0xe6a0
+  __AUTH_CONST.__objc_const: 0x551c8
   __AUTH_CONST.__objc_floatobj: 0x20
   __AUTH_CONST.__objc_intobj: 0x6a8
+  __AUTH_CONST.__objc_doubleobj: 0x30
   __AUTH_CONST.__objc_dictobj: 0x6cc0
   __AUTH_CONST.__objc_arrayobj: 0x120
-  __AUTH_CONST.__objc_doubleobj: 0x30
   __AUTH_CONST.__auth_got: 0x0
-  __AUTH.__objc_data: 0x5f0
-  __DATA.__objc_ivar: 0x6e0
+  __AUTH.__objc_data: 0x640
+  __DATA.__objc_ivar: 0x6e4
   __DATA.__data: 0x4d60
   __DATA.__bss: 0x400
   __DATA_DIRTY.__objc_data: 0x8930

   - /System/Library/PrivateFrameworks/GraphicsServices.framework/GraphicsServices
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 8024
-  Symbols:   13669
-  CStrings:  2253
+  Functions: 8035
+  Symbols:   13692
+  CStrings:  2256
 
Symbols:
+ +[CAFRetrieveMediaItemImagesControl controlIdentifier]
+ -[CAFCarConfiguration _mergePluginConfigs:]
+ -[CAFCarConfiguration pluginConfigsLock]
+ -[CAFCarConfiguration setPluginConfigsLock:]
+ -[CAFMediaSource _controlDidUpdate:]
+ -[CAFMediaSource hasRetrieveMediaItemImages]
+ -[CAFMediaSource registeredForRetrieveMediaItemImages]
+ -[CAFMediaSource retrieveMediaItemImagesControl]
+ -[CAFMediaSource retrieveMediaItemImagesDisabled]
+ -[CAFMediaSource retrieveMediaItemImagesWithIdentifiers:completion:]
+ -[CAFRetrieveMediaItemImagesControl retrieveMediaItemImagesWithIdentifiers:completion:]
+ _CAFControlTypeRetrieveMediaItemImages
+ _CARPKeyRetrieveMediaItemImagesIdentifiers
+ _CARPKeyRetrieveMediaItemImagesImages
+ _OBJC_CLASS_$_CAFRetrieveMediaItemImagesControl
+ _OBJC_IVAR_$_CAFCarConfiguration._pluginConfigsLock
+ _OBJC_METACLASS_$_CAFRetrieveMediaItemImagesControl
+ __OBJC_$_CLASS_METHODS_CAFRetrieveMediaItemImagesControl
+ __OBJC_$_INSTANCE_METHODS_CAFRetrieveMediaItemImagesControl
+ __OBJC_CLASS_RO_$_CAFRetrieveMediaItemImagesControl
+ __OBJC_METACLASS_RO_$_CAFRetrieveMediaItemImagesControl
+ ___68-[CAFMediaSource retrieveMediaItemImagesWithIdentifiers:completion:]_block_invoke
+ ___87-[CAFRetrieveMediaItemImagesControl retrieveMediaItemImagesWithIdentifiers:completion:]_block_invoke
CStrings:
+ "%s %@ plugin configs unchanged"
+ "-[CAFCarConfiguration _mergePluginConfigs:]"
+ "0x000000003200003A"
+ "RetrieveMediaItemImages"
+ "identifiers"
+ "images"
- "-[CAFCarConfiguration updateConfiguration:]"
- "-[CAFCarConfiguration updateConfiguration:pluginConfig:]"
- "-[CAFCarConfiguration updatePluginConfigs:]"
```
