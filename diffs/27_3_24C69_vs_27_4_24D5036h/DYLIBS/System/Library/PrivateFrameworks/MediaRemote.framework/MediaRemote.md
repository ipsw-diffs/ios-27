## MediaRemote

> `/System/Library/PrivateFrameworks/MediaRemote.framework/MediaRemote`

```diff

-4026.310.4.0.0
-  __TEXT.__text: 0x31ca7c
-  __TEXT.__objc_methlist: 0x2cb78
+4026.400.13.0.0
+  __TEXT.__text: 0x31d000
+  __TEXT.__objc_methlist: 0x2cba8
   __TEXT.__const: 0x750
-  __TEXT.__cstring: 0x2e1e7
-  __TEXT.__oslogstring: 0xeddf
-  __TEXT.__gcc_except_tab: 0x63f0
+  __TEXT.__cstring: 0x2e221
+  __TEXT.__oslogstring: 0xee7a
+  __TEXT.__gcc_except_tab: 0x63e8
   __TEXT.__dlopen_cstrs: 0x777
   __TEXT.__ustring: 0x7b8
-  __TEXT.__unwind_info: 0xbed8
+  __TEXT.__unwind_info: 0xbef0
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0xbce0
+  __DATA_CONST.__const: 0xbd10
   __DATA_CONST.__objc_classlist: 0x1218
   __DATA_CONST.__objc_catlist: 0x78
   __DATA_CONST.__objc_protolist: 0x260
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xfb18
+  __DATA_CONST.__objc_selrefs: 0xfb30
   __DATA_CONST.__objc_protorefs: 0x88
   __DATA_CONST.__objc_superrefs: 0x1040
   __DATA_CONST.__objc_arraydata: 0x260
   __DATA_CONST.__got: 0x14e8
   __AUTH_CONST.__const: 0x3520
   __AUTH_CONST.__cfstring: 0x24e00
-  __AUTH_CONST.__objc_const: 0x484e8
+  __AUTH_CONST.__objc_const: 0x48508
   __AUTH_CONST.__objc_intobj: 0x540
   __AUTH_CONST.__objc_arrayobj: 0x180
   __AUTH_CONST.__objc_dictobj: 0x50
   __AUTH_CONST.__objc_doubleobj: 0x10
-  __AUTH_CONST.__auth_got: 0xbe8
+  __AUTH_CONST.__auth_got: 0xbf8
   __AUTH.__objc_data: 0x5f50
-  __DATA.__objc_ivar: 0x344c
+  __DATA.__objc_ivar: 0x3450
   __DATA.__data: 0x1ca8
   __DATA.__bss: 0x9d8
   __DATA.__common: 0x8

   - /usr/lib/libMobileGestalt.dylib
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 21137
-  Symbols:   30409
-  CStrings:  6819
+  Functions: 21147
+  Symbols:   30424
+  CStrings:  6822
 
Symbols:
+ +[MRConcreteEndpoint connectionTypeForDesignatedGroupLeader:]
+ -[MRConcreteEndpoint initWithDesignatedGroupLeader:outputDevices:groupIDOverride:]
+ -[MRConcreteEndpoint initWithDesignatedGroupLeader:outputDevices:groupIDOverride:connectionType:]
+ -[MRExternalDevice undiscoverableBehavior]
+ -[MRMediaRemoteServiceClient _invalidateCachedActivePlayerPath]
+ -[MRMediaRemoteServiceClient _onQueue_invalidateActivePlayerPathIfStale]
+ -[MRMediaRemoteServiceClient _registerActivePlayerPathNotifyToken]
+ -[NSArray(MRAVAdditions) mr_containsAVOutputDeviceWithUIDs:inOutputContext:]
+ -[NSArray(MRAVAdditions) mr_containsOutputDeviceWithUIDs:]
+ _OBJC_IVAR_$_MRMediaRemoteServiceClient._activePlayerPathNotifyToken
+ __MRActivePlayerPathDidChangeNotifyName
+ __OBJC_$_CLASS_METHODS_MRConcreteEndpoint
+ ___58-[NSArray(MRAVAdditions) mr_containsOutputDeviceWithUIDs:]_block_invoke
+ ___58-[NSArray(MRAVAdditions) mr_containsOutputDeviceWithUIDs:]_block_invoke_2
+ ___63-[MRMediaRemoteServiceClient _invalidateCachedActivePlayerPath]_block_invoke
+ ___76-[NSArray(MRAVAdditions) mr_containsAVOutputDeviceWithUIDs:inOutputContext:]_block_invoke
+ ___block_descriptor_120_e8_32s40s48s56s64bs72r80r88r96r104r_e63_v40?0"NSDictionary"8"NSArray"16"MRAVEndpoint"24"NSError"32ls32l8r72l8r80l8s40l8r88l8s48l8r96l8r104l8s64l8s56l8
+ ___block_descriptor_48_e8_32s40s_e24_B16?0"AVOutputDevice"8ls32l8s40l8
+ _notify_check
+ _notify_register_check
- -[MRConcreteEndpoint initWithDesignatedGroupLeader:outputDevices:preferredSuffix:]
- -[MRConcreteEndpoint initWithDesignatedGroupLeader:outputDevices:preferredSuffix:connectionType:]
- -[MRExternalDevice disconnectWhenUndiscoverable]
- GCC_except_table77
- ___block_descriptor_112_e8_32s40s48s56s64s72bs80r88r96r104r_e46_v32?0"NSArray"8"MRAVEndpoint"16"NSError"24ls32l8r80l8r88l8s40l8r96l8s48l8r104l8s56l8s72l8s64l8
CStrings:
+ "Failed to register for activePlayerPath change notify token"
+ "Invalidating cached activePlayerPath <%{public}@>: activePlayerPath changed since last checked"
+ "com.apple.mediaremote.internal.activePlayerPathDidChange"
```
