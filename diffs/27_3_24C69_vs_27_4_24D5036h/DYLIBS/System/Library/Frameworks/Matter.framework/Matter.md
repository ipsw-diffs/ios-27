## Matter

> `/System/Library/Frameworks/Matter.framework/Matter`

```diff

-345.3.2.0.0
-  __TEXT.__text: 0x872110
-  __TEXT.__objc_methlist: 0x5f9c4
-  __TEXT.__const: 0x6432b
-  __TEXT.__gcc_except_tab: 0xc8e1c
-  __TEXT.__cstring: 0x31188
-  __TEXT.__oslogstring: 0x1c2c6
+345.4.2.0.0
+  __TEXT.__text: 0x875ed8
+  __TEXT.__objc_methlist: 0x5fab4
+  __TEXT.__const: 0x643db
+  __TEXT.__gcc_except_tab: 0xc9028
+  __TEXT.__cstring: 0x312a5
+  __TEXT.__oslogstring: 0x1c714
   __TEXT.__dlopen_cstrs: 0x45
-  __TEXT.__unwind_info: 0x52758
+  __TEXT.__unwind_info: 0x52850
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0x12fe0
-  __DATA_CONST.__objc_classlist: 0x3150
+  __DATA_CONST.__const: 0x13008
+  __DATA_CONST.__objc_classlist: 0x3158
   __DATA_CONST.__objc_protolist: 0xd0
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1cd40
+  __DATA_CONST.__objc_selrefs: 0x1ce08
   __DATA_CONST.__objc_protorefs: 0x20
-  __DATA_CONST.__objc_superrefs: 0x22e8
+  __DATA_CONST.__objc_superrefs: 0x22f0
   __DATA_CONST.__objc_arraydata: 0x38
-  __DATA_CONST.__got: 0x2478
-  __AUTH_CONST.__const: 0x1cc60
-  __AUTH_CONST.__cfstring: 0x18940
-  __AUTH_CONST.__objc_const: 0x78330
+  __DATA_CONST.__got: 0x2488
+  __AUTH_CONST.__const: 0x1ccd8
+  __AUTH_CONST.__cfstring: 0x189a0
+  __AUTH_CONST.__objc_const: 0x78438
   __AUTH_CONST.__weak_auth_got: 0x38
-  __AUTH_CONST.__objc_intobj: 0x6d80
+  __AUTH_CONST.__objc_intobj: 0x6d98
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__auth_got: 0xa08
-  __AUTH.__objc_data: 0x1ed20
+  __AUTH.__objc_data: 0x1ed70
   __AUTH.__data: 0x1a0
   __AUTH.__thread_vars: 0x30
   __AUTH.__thread_bss: 0x180
-  __DATA.__objc_ivar: 0x41b8
+  __DATA.__objc_ivar: 0x41c0
   __DATA.__data: 0x6120
   __DATA.__bss: 0x8f90
-  __DATA.__common: 0x490
+  __DATA.__common: 0x4c0
   __DATA_DIRTY.__data: 0x10
   __DATA_DIRTY.__common: 0x6b0
   - /System/Library/Frameworks/CoreBluetooth.framework/CoreBluetooth

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libdns_services.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 53285
-  Symbols:   3524
-  CStrings:  9084
+  Functions: 53339
+  Symbols:   3528
+  CStrings:  9110
 
Symbols:
+ _MTRBDXErrorDomain
+ _NSCocoaErrorDomain
+ _OBJC_CLASS_$_MTROperationalCredentialsClusterCryptoProfileChainStruct
+ _OBJC_METACLASS_$_MTROperationalCredentialsClusterCryptoProfileChainStruct
CStrings:
+ "!mReleasing"
+ "%@ event report (%p[%lu]) %@"
+ "%@ got attribute report (%p) with %lu attributes"
+ "%@ got event report (%p) with %lu events"
+ "%@ got log download response with non-file URL (scheme %@)"
+ "%@ ignoring superseded subscription reattempt timer before dispatch"
+ "%@ ignoring superseded subscription reattempt timer on the Matter queue"
+ "%@ injected attribute report (%p) with %lu attributes"
+ "%@ report %@ value %@"
+ "%@ report of %lu attributes: %lu values, %lu errors, %lu same as read cache, %lu expected value still present, %lu no data"
+ "-[MTRDeviceControllerDataStore storeClusterData:deviceData:forNodeID:]"
+ "<%@: paaCrypto:%@; paiCrypto:%@; dacCrypto:%@; >"
+ "<%@: paaSupportedProfiles:%@; paiSupportedProfiles:%@; dacSupportedProfiles:%@; >"
+ "<%@: userSetpoint:%@; humidistatMode:%@; mistType:%@; continuous:%@; sleep:%@; optimal:%@; >"
+ "Certificate does not match the requested attestation profile: %s"
+ "DoorPositionDetectionEnabled"
+ "Error: TLV nesting depth limit (%zu) exceeded"
+ "Failed to record the PASE session on the proxy transport: %s"
+ "GrabUnchecked(session)"
+ "HumidistatMode"
+ "HumidistatSystemState"
+ "IPV6_AUTOFLOWLABEL failed: %d"
+ "MTRBDXErrorDomain"
+ "No mutually supported attestation chain; using legacy device attestation"
+ "OTA provider delegate rejected BDX transfer for <%08X%08X, %d>: %@"
+ "PERSIST_FAIL_ACCEPT"
+ "PERSIST_FAIL_REJECT"
+ "ProxyTransport: message for session %u is for Session ID %u, not this proxy session's"
+ "ProxyTransport: message for session %u is not a Matter message: %s"
+ "ProxyTransport: message for session %u is too short for a Matter message"
+ "Read attribute work item [%llu] result: (%p) with %lu attributes  [0x%016llX:%@:0x%llX:0x%llX]"
+ "Received device: %@ invalid receivedAttributeReport: %@, found device: %@"
+ "Received device: %@ invalid receivedEventReport: %@, found device: %@"
+ "Received device: %@ receivedAttributeReport: (%p) with %lu attributes, found device: %@"
+ "Received device: %@ receivedEventReport: (%p) with %lu events, found device: %@"
+ "Received device: %@ stateChanged: %lu, found device: %@"
+ "Received deviceBecameActive: %@, found device: %@"
+ "Received deviceCachePrimed: %@, found device: %@"
+ "Received deviceConfigurationChanged: %@, found device: %@"
+ "Received internalStateUpdated: %@, found device: %@"
+ "Responding with RESPONDER_BUSY due to being in the middle of handling another BDX transfer"
+ "Selected attestation chain: PAA %u, PAI %u, DAC %u"
+ "Skipping AttributeStatusIB with Success status (spec violation): (%d, 0x%04X_%04X, 0x%04X_%04X)"
+ "Trying attestation chain: PAA %u, PAI %u, DAC %u"
+ "Unknown MTRBDXErrorDomain code %ld; rejecting BDX transfer with status UNKNOWN"
+ "pos.mCurrent->IsInList() && pos.mCurrent != &mNode && pos.mCurrent->mNext != &mNode"
+ "src/protocols/bdx/BusyResponder.cpp"
- "%@ got attribute report (%p) %@"
- "%@ got event report %@"
- "%@ injected attribute report (%p) %@"
- "-[MTRDeviceControllerDataStore storeClusterData:forNodeID:]"
- "<%@: paaSupportedProfiles:%@; paiSupportedProfiles:%@; dacSupportedProfiles:%@; cdSupportedProfiles:%@; >"
- "<%@: userSetpoint:%@; mode:%@; mistType:%@; continuous:%@; sleep:%@; optimal:%@; >"
- "Already in an ongoing transfer. Return"
- "Batching read attribute work item [%llu]: cannot add more work, parameter mismatch [0x%016llX:%@:0x%llx:0x%llx]"
- "Device advertised PQC device attestation, but the commissioner could not negotiate PAI and DAC certificate request profiles (PAI bitmap: 0x%x, DAC bitmap: 0x%x). Falling back to Matter legacy device attestation."
- "Error when decoding TLV container of type %s"
- "NeedsAdditionalConfiguration"
- "Read attribute work item [%llu] result: (%p) %@  [0x%016llX:%@:0x%llX:0x%llX]"
- "Received device: %@ receivedAttributeReport: %@     found device: %@"
- "Received device: %@ receivedEventReport: %@     found device: %@"
- "Received device: %@ stateChanged: %lu   found device: %@"
- "Received deviceBecameActive: %@ found device: %@"
- "Received deviceCachePrimed: %@ found device: %@"
- "Received deviceConfigurationChanged: %@ found device: %@"
- "Received internalStateUpdated: %@ found device: %@"
- "Sending Certificate Chain request to %p device"
- "SystemState"
```
