## WebKit

> `/System/Library/Frameworks/WebKit.framework/WebKit`

```diff

-626.1.17.10.7
-  __TEXT.__text: 0x157a0b8
+626.1.17.10.8
+  __TEXT.__text: 0x157a370
   __TEXT.__delay_helper: 0xdc
   __TEXT.__objc_methlist: 0x1bd08
   __TEXT.__dlsym_cstr: 0x753
   __TEXT.__getClass_cstr: 0xe10
   __TEXT.__const: 0xbf14
-  __TEXT.__gcc_except_tab: 0x871a0
+  __TEXT.__gcc_except_tab: 0x871e8
   __TEXT.__cstring: 0xf20ad
   __TEXT.__swift5_typeref: 0x1d48
   __TEXT.__constg_swiftt: 0x222c

   __AUTH.__thread_bss: 0x20
   __DATA.__objc_ivar: 0x11a4
   __DATA.__data: 0x4ab0
-  __DATA.__common: 0x1a48
+  __DATA.__common: 0x1a60
   __DATA.__bss: 0x4ed0
   __DATA_DIRTY.__objc_ivar: 0x4fc
   __DATA_DIRTY.__objc_data: 0x2198
   __DATA_DIRTY.__data: 0x53a0
-  __DATA_DIRTY.__bss: 0x2192
+  __DATA_DIRTY.__bss: 0x2172
   __DATA_DIRTY.__common: 0x3140
   - /System/Library/Frameworks/AppIntents.framework/AppIntents
   - /System/Library/Frameworks/BrowserEngineKit.framework/BrowserEngineKit

   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
   Functions: 79187
-  Symbols:   112011
+  Symbols:   112014
   CStrings:  19178
 
Symbols:
+ __ZGVZN6WebKit14NetworkProcess9singletonEvE14networkProcess
+ __ZN6WebKit14NetworkProcess9s_heapRefE
+ __ZN6WebKit29setNWParametersTrackerOptionsEPU27objcproto16OS_nw_parameters8NSObjectbbbNS_5IsRTCE
+ __ZZN6WebKit14NetworkProcess9singletonEvE14networkProcess
- __ZN6WebKit29setNWParametersTrackerOptionsEPU27objcproto16OS_nw_parameters8NSObjectbbb
Functions:
~ __ZN6WebKit14NetworkProcess15operatorNewSlowEm : 16 -> 12
~ __ZN6WebKit29setNWParametersTrackerOptionsEPU27objcproto16OS_nw_parameters8NSObjectbbb -> __ZN6WebKit29setNWParametersTrackerOptionsEPU27objcproto16OS_nw_parameters8NSObjectbbbNS_5IsRTCE : 104 -> 108
~ __ZN6WebKitL18createNWConnectionERNS_18NetworkRTCProviderEPKcS3_bRKN3WTF6StringENS_22RTCSocketCreationFlagsERKN7WebCore17RegistrableDomainE : 372 -> 376
~ __ZN6WebKit35NetworkRTCUDPSocketCocoaConnections19configureParametersEPU27objcproto16OS_nw_parameters8NSObject15nw_ip_version_t : 324 -> 328
~ __ZN6WebKit23NetworkTransportSession6createERNS_29NetworkConnectionToWebProcessEN3WTF23ObjectIdentifierGenericINS_33WebTransportSessionIdentifierTypeENS3_38ObjectIdentifierThreadSafeAccessTraitsEEEONS3_3URLEON7WebCore19WebTransportOptionsEONS3_6VectorINS3_12KeyValuePairINS3_6StringESF_EELm0ENS3_15CrashOnOverflowELm16ENS3_10FastMallocEEEONS4_INS_26WebPageProxyIdentifierTypeENS3_38ObjectIdentifierMainThreadAccessTraitsEEEONSA_12ClientOriginE : 4408 -> 5092
~ __ZN6WebKit14NetworkProcess9singletonEv : 112 -> 116
```
