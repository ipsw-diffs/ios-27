## CommCenter

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.osanalytics.osanalyticshelper"))
 		(require-not (global-name "com.apple.lsd.icons"))
 		(require-not (global-name "com.apple.biome.compute.source"))
+		(require-not (global-name "com.apple.coremedia.capturesource"))
 		(require-not (global-name "com.apple.CoreAuthentication.daemon"))
 		(require-not (global-name "com.apple.suggestd.contacts"))
 		(require-not (global-name "com.apple.callkit.callcontrollerhost"))

 		))
 		(require-not (global-name "com.apple.duetactivityscheduler"))
 		(require-not (global-name "com.apple.healthd.server"))
+		(require-not (global-name "com.apple.systemstatus"))
 		(require-not (require-any
 			(xpc-service-name "com.apple.CTParserService")
 			(xpc-service-name "com.apple.CommCenter.CallAudioService")

 		(require-not (global-name "com.apple.mobile.keybagd.UserManager.xpc"))
 		(require-not (global-name "com.apple.businessservicesd"))
 		(require-not (global-name "com.apple.apsd"))
+		(require-not (global-name "com.apple.tccd"))
 		(require-not (global-name "com.apple.backboard.hid-services.xpc"))
 		(require-not (global-name "com.apple.accountsd.accountmanager"))
 		(require-not (global-name "com.apple.DiskArbitration.diskarbitrationd"))

 		(require-not (global-name "com.apple.translationd"))
 		(require-not (global-name "com.apple.aggregated"))
 		(require-not (global-name "com.apple.lsd.open"))
+		(require-not (global-name "com.apple.audio.AURemoteIOServer"))
 		(require-not (global-name "com.apple.spotlight.SearchAgent"))
 		(require-not (global-name "com.apple.contactsd"))
 		(require-not (global-name "com.apple.nesessionmanager.flow-divert-token"))
```
