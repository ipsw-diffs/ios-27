## FitnessIntelligenceInferenceService

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.modelcatalog.catalog"))
 		(require-not (global-name "com.apple.mobileasset.autoasset"))
 		(require-not (global-name "com.apple.cfprefsd.daemon.system"))
+		(require-not (require-any
+			(global-name "com.apple.siri.accessoryinteractions.announce")
+			(global-name "com.apple.siri.accessoryinteractions.announce.assistantd")
+		))
 		(require-not (global-name "com.apple.mediaremoted.xpc"))
 		(require-not (global-name "com.apple.runningboard"))
 		(require-not (global-name "com.apple.sirittsd"))

 		(require-not (global-name "com.apple.siri.uaf.subscription.service"))
 		(require-not (global-name "com.apple.audio.AudioQueueServer"))
 		(require-not (global-name "com.apple.siri.external_request"))
+		(require-not (xpc-service-name "com.apple.audio.AudioConverterService"))
 		(require-not (global-name "com.apple.triald.namespace-management"))
 		(require-not (global-name "com.apple.logd.events"))
 		(require-not (global-name "com.apple.cfprefsd.daemon"))

 		(require-not (global-name "com.apple.logd"))
 		(require-not (global-name "com.apple.coremedia.volumecontroller.xpc"))
 		(require-not (global-name "com.apple.audio.AURemoteIOServer"))
-		(require-not (xpc-service-name "com.apple.audio.AudioConverterService"))
 		(require-not (global-name "com.apple.analyticsd"))
 		(require-not (global-name "com.apple.PowerManagement.control"))
 		(require-not (global-name "com.apple.CARenderServer"))
```
