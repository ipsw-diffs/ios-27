## assistantd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.idsremoteurlconnectionagent.embedded.auth"))
 		(require-not (global-name "com.apple.findmy.findmylocate.friendshipservice"))
 		(require-not (global-name "com.apple.siri.morphunassetsupdaterd"))
+		(require-not (require-any
+			(global-name "com.apple.assistant.device-context")
+			(global-name "com.apple.siri.attendingstates.xpc")
+		))
 		(require-not (global-name "com.apple.announced.localplaybacksession"))
 		(require-not (global-name "com.apple.storagekitd"))
 		(require-not (global-name "com.apple.vpg.arachned.imageStore"))

 		(require-not (global-name "com.apple.diagnosticd"))
 		(require-not (global-name "com.apple.appconduitd.device-connection"))
 		(require-not (global-name "com.apple.siri.localspeechrecognitionbridge.xpc"))
-		(require-not (global-name "com.apple.siri.attendingstates.xpc"))
 		(require-not (global-name "com.apple.cloudkit.partlycloudd"))
 		(require-not (global-name "com.apple.intelligenceflow.context"))
 		(require-not (global-name "com.apple.server.bluetooth.general.xpc"))

 		(require-not (global-name "com.apple.modelcatalog.catalog"))
 		(require-not (global-name "com.apple.intelligenceplatform.View"))
 		(require-not (global-name "com.apple.relatived.public"))
-		(require-not (global-name "com.apple.assistant.device-context"))
 		(require-not (global-name "com.apple.nehelper"))
 		(require-not (global-name "com.apple.mobileasset.autoasset"))
 		(require-not (global-name "com.apple.locationd.synchronous"))

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		thread_terminate
```
