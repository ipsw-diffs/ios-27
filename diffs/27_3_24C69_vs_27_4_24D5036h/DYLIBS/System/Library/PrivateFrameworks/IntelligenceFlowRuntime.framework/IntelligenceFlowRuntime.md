## IntelligenceFlowRuntime

> `/System/Library/PrivateFrameworks/IntelligenceFlowRuntime.framework/IntelligenceFlowRuntime`

```diff

-3610.25.5.501.15
-  __TEXT.__text: 0xf6a120
+3615.2.0.501.3
+  __TEXT.__text: 0xf8c788
   __TEXT.__objc_methlist: 0x112c
-  __TEXT.__const: 0x7a398
-  __TEXT.__cstring: 0x277b7
-  __TEXT.__swift5_typeref: 0x20a6e
-  __TEXT.__swift5_capture: 0x19f40
-  __TEXT.__swift5_reflstr: 0x169bd
-  __TEXT.__swift5_assocty: 0x2b20
-  __TEXT.__constg_swiftt: 0x1b238
-  __TEXT.__swift5_fieldmd: 0x1b758
+  __TEXT.__const: 0x7ac48
+  __TEXT.__swift5_typeref: 0x20e95
+  __TEXT.__swift5_capture: 0x1a340
+  __TEXT.__constg_swiftt: 0x1b64c
   __TEXT.__swift5_builtin: 0x4ec
+  __TEXT.__swift5_reflstr: 0x16cc7
+  __TEXT.__swift5_fieldmd: 0x1bb2c
+  __TEXT.__swift5_assocty: 0x2b38
+  __TEXT.__oslogstring: 0x46eec
+  __TEXT.__cstring: 0x27a83
+  __TEXT.__swift5_proto: 0x5f24
+  __TEXT.__swift5_types: 0x1fa4
+  __TEXT.__swift_as_entry: 0x2c88
+  __TEXT.__swift_as_ret: 0x3a5c
+  __TEXT.__swift_as_cont: 0x6348
+  __TEXT.__swift5_protos: 0x338
   __TEXT.__swift5_mpenum: 0x178
-  __TEXT.__swift5_protos: 0x33c
-  __TEXT.__swift5_proto: 0x5edc
-  __TEXT.__swift5_types: 0x1f60
-  __TEXT.__oslogstring: 0x46bdc
-  __TEXT.__swift_as_entry: 0x2bfc
-  __TEXT.__swift_as_ret: 0x39a8
-  __TEXT.__swift_as_cont: 0x6258
-  __TEXT.__unwind_info: 0x31de0
-  __TEXT.__eh_frame: 0x8aa6c
+  __TEXT.__unwind_info: 0x32568
+  __TEXT.__eh_frame: 0x8beac
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
   __DATA_CONST.__const: 0x360
-  __DATA_CONST.__objc_classlist: 0xa48
+  __DATA_CONST.__objc_classlist: 0xa70
   __DATA_CONST.__objc_protolist: 0x1a8
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_selrefs: 0x14e0
   __DATA_CONST.__objc_protorefs: 0xf8
   __DATA_CONST.__got: 0x0
-  __AUTH_CONST.__const: 0x64ef0
-  __AUTH_CONST.__objc_const: 0x15678
-  __AUTH_CONST.__auth_got: 0xf650
-  __AUTH.__objc_data: 0x1488
-  __AUTH.__data: 0x92f0
-  __DATA.__data: 0x11100
-  __DATA.__bss: 0x931c0
-  __DATA.__common: 0x1b40
+  __AUTH_CONST.__const: 0x65d90
+  __AUTH_CONST.__objc_const: 0x15b90
+  __AUTH_CONST.__auth_got: 0xf708
+  __AUTH.__objc_data: 0x14d8
+  __AUTH.__data: 0x98e0
+  __DATA.__data: 0x113f0
+  __DATA.__bss: 0x93b40
+  __DATA.__common: 0x1b58
   __DATA_DIRTY.__objc_data: 0x2078
-  __DATA_DIRTY.__data: 0x21ef8
+  __DATA_DIRTY.__data: 0x21c58
   __DATA_DIRTY.__bss: 0x1e300
   __DATA_DIRTY.__common: 0x988
   - /System/Library/Frameworks/AppIntents.framework/AppIntents

   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 78386
+  Functions: 79060
   Symbols:   565
-  CStrings:  7539
+  CStrings:  7569
 
CStrings:
+ "%s DefaultRuntime#checkURLSecurityForFlowTool: action %{public}s carries a URL parameter with no provenance annotation bound — refusing tool '%{private}s'"
+ "%{public}sNo companion and no browse in progress; not waiting for companion"
+ "ActAtReplyReleaseStep: the act failed: %{public}s"
+ "ActAtReplyReleaseStep: the act finished"
+ "ActAtReplyReleaseStep: the reply was released, acting"
+ "CreateEventIntent"
+ "LookupHomeEntities: types %{public}s not in allowed set for sslType '%{public}s' — rejected"
+ "No pending network metrics for turn %{public}s"
+ "RiskResolver#shouldConfirm: Injectable content not checked (skipInjectableContentConfirmation enabled), skipAll=%{bool,public}d"
+ "SearchAgent: IntentValueQuery returned no result for "
+ "SkimmerContextTool: failed to register an entity without rendering it: %{public}s"
+ "StartNavigationFlowTool"
+ "The app found no matching results for the request."
+ "URL Security - Unbound Provenance"
+ "UpdateEventIntent"
+ "Wireless metrics sample already running; turn %{public}s reuses it"
+ "[PendingIntentValueQueries] #wait background IVQ %{public}s for %{sensitive}s"
+ "[PendingIntentValueQueries] #waitUntilFinished gave up on %ld background IVQ(s) into %s"
+ "[StandardRepresentationResolver] #generateEntityQueryCandidates skipped IVQ for %s"
+ "act"
+ "actAtReplyRelease"
+ "airQualitySensor"
+ "appBundleId  "
+ "carbonDioxideSensor"
+ "carbonMonoxideSensor"
+ "com.apple.intelligenceflow.networkMetrics"
+ "filterMaintenance"
+ "garageDoorOpener"
+ "publishSpan(report:context:)"
+ "publishWirelessMetrics(context:)"
+ "resolveIVQNoResult"
+ "respond"
+ "temperatureSensor"
- "%{public}sNo companion and browsing not yet started; not waiting for companion"
- "LookupHomeEntities: type '%{public}s' / userDefinedType '%{public}s' not in allowed set for sslType '%{public}s' — rejected"
- "RiskResolver#shouldConfirm: Skipping confirmation for injectable-content tool (skipInjectableContentConfirmation enabled)"
```
