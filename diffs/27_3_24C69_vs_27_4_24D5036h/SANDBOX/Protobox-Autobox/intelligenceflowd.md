## intelligenceflowd

> Group: ⬆️ Updated

```diff

 			(global-name "com.apple.siri.sirixagent")
 			(global-name "com.apple.siri.turn.service.xpc")
 			(global-name "com.apple.speech.CommandAndControl.utility")
+			(global-name "com.apple.uiintelligenced")
 			(global-name "com.apple.visualintelligence.live-entity-stream-control")
 		))
 		(require-not (xpc-service-name "com.apple.intents.intents-helper"))

 		(require-not (global-name "com.apple.assistant.multiuser.service"))
 		(require-not (global-name "com.apple.findmy.findmylocate.locationservice"))
 		(require-not (global-name "com.apple.powerexperienced.resourceusage"))
+		(require-not (global-name "com.apple.usernotifications.usernotificationsettingsservice"))
 		(require-not (global-name "com.apple.timed.xpc"))
 		(require-not (global-name "com.apple.cloudd"))
 		(require-not (global-name "com.apple.telephonyutilities.callservicesdaemon.callprovidermanager"))

 		(require-not (global-name "com.apple.coremedia.routingcontext.xpc"))
 		(require-not (global-name "com.apple.intelligenceplatform.Knosis"))
 		(require-not (global-name "com.apple.backboard.display.services"))
+		(require-not (global-name "com.apple.linkd.liveactivity"))
 		(require-not (global-name "com.apple.iapd.xpc"))
 		(require-not (global-name "com.apple.intelligenceplatform.InternalBiome"))
 		(require-not (global-name "com.apple.carousel.connectionstatusservice"))

 		(require-not (global-name "com.apple.PowerManagement.control"))
 		(require-not (global-name "com.apple.siriactionsd.xpc"))
 		(require-not (global-name "com.apple.contactsd.support"))
-		(require-not (global-name "com.apple.corespeech.corespeechd.xpc"))
+		(require-not (global-name "com.apple.mediaexperience.endpoint.xpc"))
 		(require-not (global-name "com.apple.generativeexperiences.agentMediaStore"))
 		(require-not (global-name "com.apple.adpt.corvidiad.xpc"))
 		(require-not (global-name "com.apple.adid"))

 		(require-not (global-name "com.apple.diagnosticpipeline.service"))
 		(require-not (global-name "com.apple.assistant.audio-session-event"))
 		(require-not (global-name "com.apple.FSEvents"))
-		(require-not (global-name "com.apple.audio.AURemoteIOServer"))
+		(require-not (global-name "com.apple.coremedia.volumecontroller.xpc"))
 		(require-not (global-name "com.apple.triald.namespace-management"))
 		(require-not (global-name "com.apple.managedconfiguration.profiled"))
 		(require-not (global-name "com.apple.findmy.findmylocate.fenceservice"))

 		(require-not (global-name "com.apple.backboard.hid.services"))
 		(require-not (global-name "com.apple.corerecents.recentsd"))
 		(require-not (global-name "com.apple.xpc.amsaccountsd"))
+		(require-not (global-name "com.apple.airplay.endpoint.xpc"))
 		(require-not (global-name "com.apple.intelligenceflow.contextTool"))
 		(require-not (global-name "com.apple.datamigrator"))
-		(require-not (global-name "com.apple.coremedia.volumecontroller.xpc"))
+		(require-not (global-name "com.apple.corespeech.corespeechd.xpc"))
 		(require-not (global-name "com.apple.familycircle.agent"))
 		(require-not (global-name "com.apple.ProgressReporting"))
-		(require-not (global-name "com.apple.airplay.endpoint.xpc"))
+		(require-not (global-name "com.apple.audio.AURemoteIOServer"))
 		(require-not (global-name "com.apple.logd"))
 		(require-not (global-name "com.apple.siri.device_resolution"))
 		(require-not (global-name "com.apple.analyticsd"))

 		(require-not (global-name "com.apple.containermanagerd.system"))
 		(require-not (global-name "com.apple.siri.orchestration.intelligencesession"))
 		(require-not (global-name "com.apple.dmd.policy"))
-		(require-not (global-name "com.apple.mediaexperience.endpoint.xpc"))
 		(require-not (global-name "com.apple.ABDatabaseDoctor"))
 		(require-not (system-attribute developer-mode))
 	)

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_map_corpse_info_64
 		task_set_exc_guard_behavior
 		task_create_identity_token
```
