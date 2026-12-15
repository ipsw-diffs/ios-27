## Photos

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.findmy.findmylocate.settings"))
 		(require-not (global-name "com.apple.audio.AudioUnitServer"))
 		(require-not (global-name "com.apple.ScreenTimeSettingsAgent.private"))
+		(require-not (global-name "com.apple.replayd"))
 		(require-not (global-name "com.apple.internal.InputTester"))
 		(require-not (global-name "com.apple.GameController.gamecontrollerd.app"))
 		(require-not (global-name "com.apple.ind.cloudfeatures"))

 			(xpc-service-name "com.wispr.flowapp.flowboard")
 		))
 		(require-not (require-any
+			(xpc-service-name "anomaly.hex.mobile.keyboard")
 			(xpc-service-name "com.clusterdev.malayalam.keyboard")
 			(xpc-service-name "com.evoafuture.bettertalk.keyboard")
 			(xpc-service-name "com.hamropatro.HamroKeyboard.HamroKey")

 		(require-not (xpc-service-name "com.navercorp.smartboard.extension"))
 		(require-not (xpc-service-name "com.apple.CloudSharing.SPIHelper-iOS"))
 		(require-not (xpc-service-name "com.baidu.inputMethod.keyboard"))
+		(require-not (xpc-service-name "com.roeyaretzki.AK.EnglishKeyboard"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_map_corpse_info_64
 		task_set_exc_guard_behavior
 		task_create_identity_token
```
