## WiFiPolicy

> `/System/Library/PrivateFrameworks/WiFiPolicy.framework/WiFiPolicy`

```diff

-1079.4.0.0.0
-  __TEXT.__text: 0xe3fa8
-  __TEXT.__objc_methlist: 0x13eb0
+1081.1.0.0.0
+  __TEXT.__text: 0xe43ac
+  __TEXT.__objc_methlist: 0x13ec0
   __TEXT.__const: 0x888
-  __TEXT.__cstring: 0x25edb
+  __TEXT.__cstring: 0x25eab
   __TEXT.__oslogstring: 0x550e
-  __TEXT.__gcc_except_tab: 0x190c
+  __TEXT.__gcc_except_tab: 0x1914
   __TEXT.__dlopen_cstrs: 0xa8
   __TEXT.__ustring: 0x82
   __TEXT.__constg_swiftt: 0x180

   __TEXT.__swift5_fieldmd: 0xb4
   __TEXT.__swift5_types: 0xc
   __TEXT.__swift5_capture: 0x34
-  __TEXT.__unwind_info: 0x2a08
+  __TEXT.__unwind_info: 0x2a10
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_protolist: 0x118
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x8
-  __DATA_CONST.__objc_selrefs: 0xb098
+  __DATA_CONST.__objc_selrefs: 0xb0b0
   __DATA_CONST.__objc_protorefs: 0x28
   __DATA_CONST.__objc_superrefs: 0x4e0
   __DATA_CONST.__objc_arraydata: 0x1550
-  __DATA_CONST.__got: 0xbc0
+  __DATA_CONST.__got: 0xbc8
   __AUTH_CONST.__const: 0x600
-  __AUTH_CONST.__cfstring: 0x20f40
+  __AUTH_CONST.__cfstring: 0x20f60
   __AUTH_CONST.__objc_const: 0x25c20
   __AUTH_CONST.__weak_auth_got: 0x10
   __AUTH_CONST.__objc_intobj: 0x1aa0

   __AUTH.__objc_data: 0x668
   __DATA.__objc_ivar: 0x25a0
   __DATA.__data: 0x1ca0
-  __DATA.__bss: 0x48
+  __DATA.__bss: 0x49
   __DATA_DIRTY.__objc_data: 0x35a8
   __DATA_DIRTY.__data: 0x160
   __DATA_DIRTY.__bss: 0x390

   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 7246
-  Symbols:   12041
-  CStrings:  5335
+  Functions: 7247
+  Symbols:   12044
+  CStrings:  5336
 
Symbols:
+ +[WiFiUsagePrivacyFilter redactPrivacySensitiveData]
+ _OBJC_CLASS_$_CWFInterface
+ __isSeedInstall
Functions:
~ -[WFMeasure initWithType:andReason:prevTestedOptions:prevTestedTrafficClass:andInterfaceName:] : 1560 -> 1572
~ -[WiFiUsageLinkSession performLinkTestFor:isTriggeredByFault:] : 964 -> 932
~ ___42+[TBTileMO removeTilesUsingPredicate:moc:]_block_invoke : 344 -> 372
~ -[TBCoreDataSource cacheFetchResponse:completionHandler:] : 3292 -> 3532
~ ___48+[TBNetworkMO removeNetworksUsingPredicate:moc:]_block_invoke : 160 -> 188
~ -[WiFi3BarsNetwork initWithNetwork:] : 844 -> 888
~ -[WiFi3BarsNetwork containsAccessPointMatchingBSSIDs:] : 136 -> 152
~ -[WiFiUsageSession _generateState] : 988 -> 968
~ -[WFBlacklistEngine removeBlacklistedStateWithUnblacklistType:] : 2912 -> 3004
~ -[WFBlacklistEngine removeExpiredBlacklistedState:] : 2820 -> 2968
~ -[WFBlacklistEngine clearTriggerForNetworkWithUnblacklistReason:reason:] : 2984 -> 3004
~ -[WFBlacklistEngine networkRemovedForSsid:] : 996 -> 1044
~ -[WFBlacklistEngine _meetsThresholds:count:perSsid:bssid:ssid:] : 700 -> 720
~ -[WFBlacklistEngine retrieveBlacklistedNetworkSsids:] : 748 -> 772
~ -[WFBlackListNode addBlacklistedStateHistory:state:reason:reasonData:] : 516 -> 536
~ -[WiFiUsageRealTimeCoexSession setSteeringRequest:preferredChannel:preferredBand:preferredSSID:targetSSIDDiffersFromCurrent:preferredBSS:ssidIsSplit:transitionCandidates:] : 492 -> 552
~ -[WiFiUsageLQMWindowAnalysis _generateState] : 1584 -> 1760
~ +[WiFiUsagePrivacyFilter initialize] : 40 -> 52
~ +[WiFiUsagePrivacyFilter isInternalOrSeedInstall] : 12 -> 28
+ +[WiFiUsagePrivacyFilter redactPrivacySensitiveData]
CStrings:
+ "%s: %ld results for tile[%ld] (key: %@) available"
+ "%s: saving empty tile (key: %@)"
+ "<redacted>"
+ "redactedForWiFi"
- "%s Rejected due to [WiFiUsagePrivacyFilter isInternalInstall]\n"
- "%s: %ld results for tile[%ld] (key: %ld) available"
- "%s: saving empty tile (key: %ld)"
```
