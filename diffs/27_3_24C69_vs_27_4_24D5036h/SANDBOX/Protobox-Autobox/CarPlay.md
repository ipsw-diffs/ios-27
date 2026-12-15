## CarPlay

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.audioanalyticsd"))
 		(require-not (global-name "com.apple.bluetooth.xpc"))
 		(require-not (global-name "com.apple.diagnosticd"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.siri.audiopowerupdate.xpc"))
 		(require-not (global-name "com.apple.CarAssetUtils.variants"))
 		(require-not (global-name "com.apple.usernotifications.listener"))

 		(require-not (global-name "com.apple.spotlight.IndexAgent"))
 		(require-not (global-name "com.apple.usernotifications.usernotificationsettingsservice"))
 		(require-not (global-name "com.apple.muranod.listener"))
+		(require-not (global-name "com.apple.timed.xpc"))
 		(require-not (global-name "com.apple.abm.helper.mobile"))
 		(require-not (global-name "com.apple.telephonyutilities.callservicesdaemon.callstatecontroller"))
 		(require-not (global-name "com.apple.siri.activation.service"))

 		(require-not (global-name "com.apple.swiftuitracingsupport.xpc"))
 		(require-not (global-name "com.apple.calaccessd"))
 		(require-not (global-name "com.apple.appprotectiond.read"))
+		(require-not (local-name "com.apple.iphone.axserver"))
 		(require-not (local-name "com.apple.accessibility.gax.client"))
 		(require-not (xpc-service-name "com.apple.SiriTTSService.TrialProxy"))
 		(require-not (xpc-service-name "com.apple.MFAAuthentication.MFAANetwork"))

 		(require-not (xpc-service-name "com.apple.EventTimingProfileService"))
 		(require-not (xpc-service-name "com.apple.ImageIOXPCService"))
 		(require-not (xpc-service-name "com.apple.swiftuitracingsupport.xpc"))
+		(require-not (xpc-service-name "com.apple.TextInputUI.SystemKeyboard"))
 		(require-not (xpc-service-name "com.apple.accessibility.AccessibilityUIServer"))
+		(require-not (xpc-service-name "com.apple.airplay.overlays.service"))
+		(require-not (xpc-service-name "com.apple.ctcategories.service"))
+		(require-not (xpc-service-name "com.apple.carplayvideooverlayd.service"))
 		(require-not (require-any
 			(xpc-service-name "com.apple.CarPlayScreenshotService")
 			(xpc-service-name "com.apple.CarPlayVideoOverlayd")

 			(xpc-service-name "com.apple.carplayvideooverlayd")
 			(xpc-service-name "com.apple.carplayvideooverlayd.internal")
 		))
-		(require-not (xpc-service-name "com.apple.airplay.overlays.service"))
-		(require-not (xpc-service-name "com.apple.ctcategories.service"))
-		(require-not (xpc-service-name "com.apple.carplayvideooverlayd.service"))
 		(require-not (xpc-service-name "com.apple.intents.intents-helper"))
 		(require-any
 			(require-all
```
