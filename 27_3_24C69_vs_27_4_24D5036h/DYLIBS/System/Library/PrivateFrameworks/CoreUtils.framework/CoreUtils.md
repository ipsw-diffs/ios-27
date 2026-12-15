## CoreUtils

> `/System/Library/PrivateFrameworks/CoreUtils.framework/CoreUtils`

```diff

-920.6.0.0.0
-  __TEXT.__text: 0x1198b8
+930.2.0.0.0
+  __TEXT.__text: 0x119b9c
   __TEXT.__objc_methlist: 0xa168
-  __TEXT.__cstring: 0x1da97
-  __TEXT.__const: 0x229c
-  __TEXT.__gcc_except_tab: 0x1bcc
-  __TEXT.__oslogstring: 0x4a72
-  __TEXT.__unwind_info: 0x3a80
+  __TEXT.__cstring: 0x1db1a
+  __TEXT.__const: 0x22ac
+  __TEXT.__gcc_except_tab: 0x1be0
+  __TEXT.__oslogstring: 0x4ac2
+  __TEXT.__unwind_info: 0x3a88
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 5835
-  Symbols:   10261
-  CStrings:  4883
+  Functions: 5836
+  Symbols:   10262
+  CStrings:  4889
 
Symbols:
+ GCC_except_table5418
+ GCC_except_table5429
+ GCC_except_table5679
+ GCC_except_table5692
+ __PairingSessionFindPeerKeychain
- GCC_except_table5417
- GCC_except_table5428
- GCC_except_table5677
- GCC_except_table5691
Functions:
~ ___47-[CUSystemMonitorImp _invokeBlock:passingTest:]_block_invoke : 32 -> 40
~ ___51-[CUSystemMonitorImp _systemUIMonitorChangedFlags:]_block_invoke : 92 -> 96
~ ___37-[CUSystemMonitorImp _screenChanged:]_block_invoke : 92 -> 96
~ _LogHTTP : 812 -> 924
~ ___38-[CUSystemMonitorImp _callInfoChanged]_block_invoke : 92 -> 96
~ ___58-[CUSystemMonitorImp _screenStateMonitorUpdateWithLayout:]_block_invoke : 92 -> 96
~ ___42-[CUSystemMonitorImp _screenLockedChanged]_block_invoke : 92 -> 96
~ ___63-[CUSystemMonitorImp _systemConfigNetInterfaceChanged:initial:]_block_invoke : 92 -> 96
~ -[CUPairingDaemon _savePairedPeer:options:removeAdminAllowed:] : 3068 -> 3436
~ ___51-[CUSystemMonitorImp _bluetoothAddressMonitorStart]_block_invoke.83 : 92 -> 96
~ ___40-[CUSystemMonitorImp _familyGetMembers:]_block_invoke.105 : 92 -> 96
~ ___51-[CUSystemMonitorImp _locationVisitUpdate:arrived:]_block_invoke : 92 -> 96
~ ___34-[CUSystemMonitorImp _manateeRead]_block_invoke.136 : 92 -> 96
~ ___64-[CUSystemMonitorImp _meDeviceCheckCompletion:error:firstCheck:]_block_invoke : 92 -> 96
~ ___38-[CUSystemMonitorImp _meDeviceUpdate:]_block_invoke : 92 -> 96
~ ___51-[CUSystemMonitorImp _motionMonitorHandleActivity:]_block_invoke : 92 -> 96
~ ___55-[CUSystemMonitorImp _motionMonitorOrientationChanged:]_block_invoke : 92 -> 96
~ ___58-[CUSystemMonitorImp _netInterfaceMonitorHandleActivated:]_block_invoke : 92 -> 96
~ ___58-[CUSystemMonitorImp _netInterfaceMonitorHandleActivated:]_block_invoke_3 : 92 -> 96
~ ___58-[CUSystemMonitorImp _netInterfaceMonitorHandleActivated:]_block_invoke_5 : 92 -> 96
~ ___61-[CUSystemMonitorImp _netInterfaceMonitorHandleFlagsChanged:]_block_invoke : 92 -> 96
~ ___65-[CUSystemMonitorImp _netInterfaceMonitorHandlePrimaryIPChanged:]_block_invoke : 92 -> 96
~ ___70-[CUSystemMonitorImp _netInterfaceMonitorHandlePrimaryNetworkChanged:]_block_invoke : 92 -> 96
~ ___49-[CUSystemMonitorImp _powerUnlimitedMonitorStart]_block_invoke.191 : 92 -> 96
~ ___46-[CUSystemMonitorImp _primaryAppleIDChanged2:]_block_invoke : 92 -> 96
~ ___62-[CUSystemMonitorImp _regionMonitorUpdateLocationsOfInterest:]_block_invoke : 92 -> 96
~ ___46-[CUSystemMonitorImp _regionMonitorUpdateMCC:]_block_invoke : 92 -> 96
~ ___51-[CUSystemMonitorImp _rotatingIdentifierTimerFired]_block_invoke : 92 -> 96
~ ___53-[CUSystemMonitorImp _systemConfigSystemNameChanged:]_block_invoke : 92 -> 96
~ ___45-[CUSystemMonitorImp _systemLockStateUpdate:]_block_invoke : 92 -> 96
~ ___47-[CUSystemMonitorImp _firstUnlockMonitorCheck:]_block_invoke : 92 -> 96
~ ___47-[CUSystemMonitorImp _wifiMonitorStateChanged:]_block_invoke : 92 -> 96
~ ___42-[CUSystemMonitor activateWithCompletion:]_block_invoke.733 : 160 -> 164
~ -[CUSystemMonitor invalidate] : 124 -> 128
~ ___29-[CUSystemMonitor invalidate]_block_invoke : 656 -> 568
~ _PairingSessionFindPeerEx : 2168 -> 1636
~ _PairingSessionSavePeer : 1400 -> 1520
+ __PairingSessionFindPeerKeychain
CStrings:
+ "### Reject key change for existing peer: %.*s"
+ "### Reject key change for existing peer: %@"
+ "%.1H\n"
+ "%s%{text}%s"
+ "%{text}%s"
+ "<< BINARY DATA >>\n"
+ "OSStatus PairingSessionSavePeer(PairingSessionRef, const void *, size_t, const uint8_t *)"
+ "Replacing key for existing peer: %@"
- "%s%{text}%{text}%s"
- "%s%{text}<< BINARY DATA >>\n%.1H\n"
```
