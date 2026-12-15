## spotlightknowledged.updater

> Group: ⬆️ Updated

```diff

 			(global-name "com.apple.cascade.donationrequest.SensedUserContext.Pattern")
 			(global-name "com.apple.cascade.donationrequest.SensedUserContext.Person")
 			(global-name "com.apple.cascade.donationrequest.SensedUserContext.Place")
-			(global-name "com.apple.cascade.donationrequest.Siri.ConversationRecap")
 			(global-name "com.apple.cascade.donationrequest.Siri.Transcript.Turn")
 		))
 		(require-not (require-any

 		))
 		(require-not (global-name "com.apple.appleneuralengine"))
 		(require-not (global-name "com.apple.symptom_diagnostics"))
+		(require-not (require-any
+			(global-name "com.apple.agentmanager.server.itemStatus")
+			(global-name "com.apple.cascade.donationrequest.Siri.ConversationRecap")
+		))
 		(require-not (global-name "com.apple.duetactivityscheduler"))
 		(require-not (global-name "com.apple.mobileassetd.v2"))
 		(require-not (global-name "com.apple.lsd.mapdb"))

 		(require-not (global-name "com.apple.cfprefsd.daemon.system"))
 		(require-not (global-name "com.apple.TextUnderstanding.DocumentUnderstandingHarvesting"))
 		(require-not (global-name "com.apple.runningboard"))
-		(require-not (global-name "com.apple.agentmanager.server.itemStatus"))
 		(require-not (global-name "com.apple.logd.admin"))
 		(require-not (global-name "com.apple.PowerManagement.control"))
 		(require-not (global-name "com.apple.siri.uaf.subscription.service"))
```
