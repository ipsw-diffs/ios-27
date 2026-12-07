## DoNotDisturbServer

> `/System/Library/PrivateFrameworks/DoNotDisturbServer.framework/DoNotDisturbServer`

```diff

 511.3.10.0.0
-  __TEXT.__text: 0xc4d1c
-  __TEXT.__objc_methlist: 0xac7c
+  __TEXT.__text: 0xc51b0
+  __TEXT.__objc_methlist: 0xac8c
   __TEXT.__const: 0x748
-  __TEXT.__cstring: 0x8f25
-  __TEXT.__oslogstring: 0x11ddf
-  __TEXT.__gcc_except_tab: 0x10d8
+  __TEXT.__cstring: 0x8fe5
+  __TEXT.__oslogstring: 0x11e8f
+  __TEXT.__gcc_except_tab: 0x10ec
   __TEXT.__dlopen_cstrs: 0x59
   __TEXT.__swift5_typeref: 0x29c
   __TEXT.__swift5_capture: 0x160

   __TEXT.__swift_as_entry: 0x2c
   __TEXT.__swift_as_ret: 0x2c
   __TEXT.__swift_as_cont: 0x2c
-  __TEXT.__unwind_info: 0x2a88
+  __TEXT.__unwind_info: 0x2aa0
   __TEXT.__eh_frame: 0x578
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0

   __DATA_CONST.__objc_catlist: 0x150
   __DATA_CONST.__objc_protolist: 0x3f0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x4ec0
+  __DATA_CONST.__objc_selrefs: 0x4ee0
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x400
   __DATA_CONST.__objc_arraydata: 0x358
   __DATA_CONST.__got: 0xf28
   __AUTH_CONST.__const: 0x1198
-  __AUTH_CONST.__cfstring: 0x7b60
+  __AUTH_CONST.__cfstring: 0x7c20
   __AUTH_CONST.__objc_const: 0x26b68
   __AUTH_CONST.__objc_arrayobj: 0x108
   __AUTH_CONST.__objc_intobj: 0x2d0

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 3986
-  Symbols:   7314
-  CStrings:  2309
+  Functions: 3987
+  Symbols:   7316
+  CStrings:  2313
 
Symbols:
+ -[IDSDevice(DNDServer) _dnds_logWithType:message:]
+ GCC_except_table30
+ _DNDSLoggableDeviceIdentifier
- GCC_except_table29
Functions:
~ -[DNDSPairedDeviceStateMonitor service:devicesChanged:] : 208 -> 440
~ -[DNDSPairedDeviceStateMonitor _queue_updateCloudDevices] : 1348 -> 1312
~ -[DNDSServer _queue_handlePairedDeviceAndSyncSettingsChange] : 956 -> 960
+ _DNDSLoggableDeviceIdentifier
+ -[IDSDevice(DNDServer) _dnds_logWithType:message:]
~ -[DNDSPairedDeviceStateMonitor _getCurrentPairedDevice] : 1584 -> 1552
~ -[DNDSPairedDeviceStateMonitor service:nearbyDevicesChanged:] : 180 -> 412
~ -[DNDSModernAssertionSyncManager syncService:didReceiveMessage:withVersionNumber:messageType:fromDeviceIdentifier:] : 340 -> 384
~ -[DNDSIDSSyncService service:account:incomingMessage:fromID:context:] : 884 -> 1020
~ _DNDSRedactSysdiagnose : 88 -> 92
~ ___55-[DNDSRemoteServiceProvider handleMeDeviceStateUpdate:]_block_invoke : 312 -> 316
- -[DNDSPairedDeviceStateMonitor _getCurrentPairedDevice].cold.2
~ -[DNDSModernAssertionSyncManager syncService:shouldAcceptIncomingMessage:withVersionNumber:messageType:fromDeviceIdentifier:].cold.2 : 84 -> 140
~ -[DNDSModernAssertionSyncManager _queue_handleMessage:withVersionNumber:fromDeviceIdentifier:].cold.3 : 60 -> 112
~ ___112-[DNDSIDSSyncEngine syncService:shouldAcceptIncomingMessage:withVersionNumber:messageType:fromDeviceIdentifier:]_block_invoke.cold.2 : 100 -> 152
CStrings:
+ "%{public}@: deviceIdentifier=%{public}@, model=%{public}@, build=%{public}@, isLocallyPaired=%{BOOL}d, isActive=%{BOOL}d, isConnected=%{BOOL}d, isNearby=%{BOOL}d, isCloudConnected=%{BOOL}d, device=%{private}@"
+ "<unresolved IDS sender>"
+ "Cloud devices changed; monitor=%{public}@, previousDevices=%{private}@, devices=%{private}@"
+ "Current DND sync status: local device=%{private}@, cloud devices=%{private}@, settings=%{public}@"
+ "Delivering 'Me Device' state update: pid=%d, meDeviceStatus=%{public}@, meDeviceName=%{private}@, connection=%{public}@"
+ "Device class or sync protocol was invalid: device=%{private}@"
+ "Device class was invalid, deviceType=%ld"
+ "Device not found in paired device registry"
+ "Device protocol version was invalid"
+ "Devices changed"
+ "Devices changed, count=%lu"
+ "Did receive updated 'Me Device' state, will handle; meDeviceStatus=%{public}@, meDeviceName=%{private}@"
+ "Ignoring device: isConnected=%{BOOL}d, isActive=%{BOOL}d, isCloudConnected:%{BOOL}d, device=%{private}@"
+ "Ignoring paired device state; coalesced back to the original device: %{private}@"
+ "Informing delegates of coalesced paired device state changed: from=%{private}@, to=%{private}@"
+ "Nearby devices changed"
+ "Nearby devices changed, count=%lu"
+ "Paired device did not change: current=%{private}@"
+ "Paired device state changed: from=%{private}@, to=%{private}@; waiting to coalesce for %@s"
+ "Paired device state returned to previously-paired device. Cancelling delegate callbacks. device=%{private}@"
+ "Paired devices updated; monitor=%{public}@, previousDevice=%{private}@, device=%{private}@"
+ "Pairing ID and data store of current watch was invalid; device=%{private}@, pairingID=%{private}@, pairingDataStore=%{private}@"
+ "Received message from sync service; syncService=%p, message=%{private}@, versionNumber=%lu, deviceIdentifier=%{public}@"
+ "Received sync data: service=%{public}@, account=%{private}@, accountServiceName=%{public}@, accountIsActive=%{BOOL}d, accountCanSend=%{BOOL}d, identifier=%{public}@, message=%{private}@, fromID=%{private}@, deviceIdentifier=%{public}@, context=%{private}@"
+ "Rejecting incoming message as it is not from the active device: deviceIdentifier=%{public}@, pairedDevice=%{private}@"
+ "Send sync data: identifier=%{public}@; Destinations: %{private}@"
+ "findmylocate: current 'Me Device' state determined; meDeviceStatus=%{public}@, meDeviceName=%{private}@"
+ "findmylocate: current 'Me Device' state loaded from store; meDeviceStatus=%{public}@, meDeviceName=%{private}@"
+ "notifying listeners of a change to 'Me Device' state; meDeviceStatus=%{public}@, meDeviceName=%{private}@"
- "Cloud devices changed; monitor=%{public}@, previousDevices=%{public}@, devices=%{public}@"
- "Current DND sync status: local device=%{public}@, cloud devices=%{public}@, settings=%{public}@"
- "Delivering 'Me Device' state update: pid=%d, meDeviceStatus=%{public}@, meDeviceName=%{public}@, connection=%{public}@"
- "Device class or sync protocol was invalid: device=%{public}@"
- "Device class was invalid: device=%{public}@"
- "Device not found in paired device registry: device=%{public}@"
- "Device protocol version was invalid: device=%{public}@"
- "Devices changed, devices=%{public}@"
- "Did receive updated 'Me Device' state, will handle; meDeviceStatus=%{public}@, meDeviceName=%{public}@"
- "Ignoring device: isConnected=%{BOOL}d, isActive=%{BOOL}d, isCloudConnected:%{BOOL}d, device=%{public}@"
- "Ignoring paired device state; coalesced back to the original device: %{public}@"
- "Informing delegates of coalesced paired device state changed: from=%{public}@, to=%{public}@"
- "Nearby devices changed, devices=%{public}@"
- "Paired device did not change: current=%{public}@"
- "Paired device state changed: from=%{public}@, to=%{public}@; waiting to coalesce for %@s"
- "Paired device state returned to previously-paired device. Cancelling delegate callbacks. device=%{public}@"
- "Paired devices updated; monitor=%{public}@, previousDevice=%{public}@, device=%{public}@"
- "Pairing ID and data store of current watch was invalid; device=%{public}@, pairingID=%{public}@, pairingDataStore=%{public}@"
- "Received message from sync service; syncService=%p, message=%{public}@, versionNumber=%lu, deviceIdentifier=%{public}@"
- "Received sync data: service=%{public}@, account=%{public}@, identifier=%{public}@, message=%{public}@, deviceIdentifier=%@, context=%{public}@"
- "Rejecting incoming message as it is not from the active device: deviceIdentifier=%{public}@, pairedDevice=%{public}@"
- "Send sync data: identifier=%{public}@; Destinations: %@"
- "findmylocate: current 'Me Device' state determined; meDeviceStatus=%{public}@, meDeviceName=%{public}@"
- "findmylocate: current 'Me Device' state loaded from store; meDeviceStatus=%{public}@, meDeviceName=%{public}@"
- "notifying listeners of a change to 'Me Device' state; meDeviceStatus=%{public}@, meDeviceName=%{public}@"
```
