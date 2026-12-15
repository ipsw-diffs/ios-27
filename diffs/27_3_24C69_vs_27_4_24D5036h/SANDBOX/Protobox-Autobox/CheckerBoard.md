## CheckerBoard

> Group: ⬆️ Updated

```diff

 		(iokit-registry-entry-class "AppleS8000AESAccelerator")
 		(iokit-registry-entry-class "AppleSPUHIDDriver")
 		(iokit-registry-entry-class "AppleSPUHIDEventDriver")
+		(iokit-registry-entry-class "AppleVirtIONeuralEngineDevice")
 		(iokit-registry-entry-class "IOMobileFramebuffer")
 		(iokit-registry-entry-class "IOPMrootDomain")
 		(iokit-registry-entry-class "IOSurfaceRoot")

 		(require-not (global-name "com.apple.trustd"))
 		(require-not (global-name "com.apple.coremedia.mediaplaybackd.sandboxserver.xpc"))
 		(require-not (global-name "com.apple.bird.token"))
+		(require-not (global-name "com.apple.nano.nanoregistry.paireddeviceregistry"))
 		(require-not (global-name "com.apple.inputanalyticsd"))
 		(require-not (global-name "com.apple.system.notification_center"))
 		(require-not (global-name "com.apple.inputservice.input-ui-host"))

 		(require-not (global-name "com.apple.diagnosticd"))
 		(require-not (global-name "com.apple.private.corewifi.internal-xpc"))
 		(require-not (global-name "com.apple.server.bluetooth.general.xpc"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.telephonyutilities.callservicesdaemon.callcapabilities"))
 		(require-not (global-name "com.apple.dasd.end-prewarm"))
 		(require-not (global-name "com.apple.wifi.manager"))

 		(require-not (global-name "com.apple.managedconfiguration.profiled.public"))
 		(require-not (global-name "com.apple.pasteboard.pasted"))
 		(require-not (global-name "com.apple.pluginkit.pkd"))
+		(require-not (global-name "com.apple.dt.xctestd.target"))
 		(require-not (global-name "com.apple.systemstatus.publisher"))
 		(require-not (global-name "com.apple.audio.AudioSession"))
 		(require-not (global-name "com.apple.fontservicesd"))
```
