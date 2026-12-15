## IDSFoundation

> `/System/Library/PrivateFrameworks/IDSFoundation.framework/IDSFoundation`

```diff

-2003.300.71.0.0
-  __TEXT.__text: 0x518174
-  __TEXT.__objc_methlist: 0x1c594
-  __TEXT.__const: 0x40cd0
-  __TEXT.__cstring: 0x3659d
-  __TEXT.__oslogstring: 0x2df6a
-  __TEXT.__gcc_except_tab: 0xc234
+2003.400.1.0.0
+  __TEXT.__text: 0x51957c
+  __TEXT.__objc_methlist: 0x1c5c4
+  __TEXT.__const: 0x40ce0
+  __TEXT.__cstring: 0x3672d
+  __TEXT.__oslogstring: 0x2e29a
+  __TEXT.__gcc_except_tab: 0xc250
   __TEXT.__dlopen_cstrs: 0xac
   __TEXT.__ustring: 0x188
   __TEXT.__swift5_typeref: 0xbbf2

   __TEXT.__swift5_acfuncs: 0x1cc
   __TEXT.__swift5_mpenum: 0x164
   __TEXT.__swift5_types2: 0x20
-  __TEXT.__unwind_info: 0x14b30
+  __TEXT.__unwind_info: 0x14b40
   __TEXT.__eh_frame: 0x16824
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0x68
   __DATA_CONST.__objc_protolist: 0x250
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xb668
+  __DATA_CONST.__objc_selrefs: 0xb688
   __DATA_CONST.__objc_protorefs: 0xb0
   __DATA_CONST.__objc_superrefs: 0xb48
   __DATA_CONST.__objc_arraydata: 0x1558
   __DATA_CONST.__got: 0x1590
   __AUTH_CONST.__const: 0x1b188
-  __AUTH_CONST.__cfstring: 0x2da80
-  __AUTH_CONST.__objc_const: 0x3ff08
+  __AUTH_CONST.__cfstring: 0x2db60
+  __AUTH_CONST.__objc_const: 0x3ff48
   __AUTH_CONST.__objc_intobj: 0xc60
   __AUTH_CONST.__objc_doubleobj: 0x20
   __AUTH_CONST.__objc_dictobj: 0x78

   __AUTH_CONST.__auth_got: 0x2aa0
   __AUTH.__objc_data: 0xa688
   __AUTH.__data: 0xb298
-  __DATA.__objc_ivar: 0x29d8
+  __DATA.__objc_ivar: 0x29e0
   __DATA.__data: 0xf770
   __DATA.__crash_info: 0x148
   __DATA.__bss: 0x68220

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswift_StringProcessing.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 32366
-  Symbols:   5153
-  CStrings:  8584
+  Functions: 32370
+  Symbols:   5156
+  CStrings:  8600
 
Symbols:
+ _IDSLinkPacketBufferCreateTestCommand
+ _OBJC_IVAR_$_IDSGFTGL._deferredRemoteRelayInterfaceInfo
+ _OBJC_IVAR_$_IDSGFTGL._sessionDisallowsP2P
CStrings:
+ "Anqe Qrtest"
+ "Anqe Qrtest Watch"
+ "IDSGLLinkEngineCommon.linkDidFail: %s: not awaiting a connect (%s); ignoring server error %ld"
+ "IDSGLLinkEngineCommon.linkDidFail: %s: refused with server error %ld after %ld retries; leaving it failed"
+ "IDSGLLinkEngineCommon.offerAgainAfterConnectBackoff: %s: connect request %s (%ld attempt(s) in a row came back with nothing); connectable again, but not before %s"
+ "IDSGLLinkEngineCommon.offerAgainAfterConnectBackoff: %s: no link"
+ "IDSGLLinkEngineCommon.offerAgainAfterConnectBackoff: %s: not awaiting a connect (%s); nothing to report"
+ "[U+1] P2P is disallowed by the session."
+ "[U+1] There are multiple relaySessionIDs - cannot use this relayInterface Info yet"
+ "[U+1] There is no relaySessionID found - cannot use this relayInterface Info yet"
+ "[U+1] _applyRemoteRelayInterfaceInfo: couldn't get any candidate pairs, return"
+ "[U+1] _applyRemoteRelayInterfaceInfo: keeping it until a shared relay link connects"
+ "[U+1] _processCommandRelayInterfaceInfo: our RelayInterfaceInfo timed out but the peer's arrived; sending ours again"
+ "[U+1] applying the RelayInterfaceInfo kept from before %@ connected"
+ "_setCandidatePairConnected: no linkID for %@, not announcing it"
+ "allocbind for link %@ got server error %d; LinkEngine retries it after its connect back-off"
+ "com.apple.private.alloy.anqe.qrtest"
+ "com.apple.private.alloy.anqe.qrtest.watch"
+ "setInitialRemoteDeviceVersion: version: %u"
+ "skip sending link disconnected for %@: linkID %d is no longer its own."
+ "was not attempted"
+ "was refused with server error "
- "IDSGLLinkEngineCommon.linkConnectNotAttempted: %s: connect request was not attempted (%ld attempt(s) in a row came back with nothing); connectable again, but not before %s"
- "IDSGLLinkEngineCommon.linkConnectNotAttempted: %s: no link"
- "IDSGLLinkEngineCommon.linkConnectNotAttempted: %s: not awaiting a connect (%s); nothing to report"
- "[U+1] There are multiple relaySessionIDs - ignore this relayInterface Info"
- "[U+1] There is no relaySessionID found - ignore this relayInterface Info"
- "[U+1] _processCommandRelayInterfaceInfo: couldn't get any candidate pairs, return"
```
