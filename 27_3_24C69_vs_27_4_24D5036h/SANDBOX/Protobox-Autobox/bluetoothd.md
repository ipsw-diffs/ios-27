## bluetoothd

> Group: ⬆️ Updated

```diff

 		(iokit-registry-entry-class "AppleBluetoothModule")
 		(iokit-registry-entry-class "AppleConvergedIPCBTIInterface")
 		(iokit-registry-entry-class "AppleConvergedIPCOLYBTControl")
+		(iokit-registry-entry-class "AppleCredentialManager")
 		(iokit-registry-entry-class "AppleJPEGDriver")
 		(iokit-registry-entry-class "AppleKeyStore")
 		(iokit-registry-entry-class "AppleM2ScalerCSCDriver")

 		(require-not (global-name "com.apple.telephonyutilities.callservicesdaemon.conversationmanager"))
 		(require-not (global-name "com.apple.lsd.open"))
 		(require-not (global-name "com.apple.iohideventsystem"))
+		(require-not (global-name "com.apple.deviceconfigurationd.publisher"))
 		(require-not (global-name "com.apple.private.corewifi.mobilewifi-xpc"))
 		(require-not (global-name "com.apple.icloud.searchpartyd.ownersession"))
 		(require-not (global-name "com.apple.aggregated"))

 		(require-not (global-name "com.apple.centaurid.xpc"))
 		(require-not (global-name "com.apple.BluetoothCloudServices"))
 		(require-not (global-name "com.apple.homed.xpc"))
+		(require-not (global-name "com.apple.deviceconfigurationd.consumer"))
 		(require-not (global-name "com.apple.contactsd.support"))
 		(require-not (global-name "com.apple.containermanagerd.system"))
 		(require-not (global-name "com.apple.server.bluetooth.le.att.xpc"))
```
