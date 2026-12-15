## audiomxd

> Group: ⬆️ Updated

```diff

 			(xpc-service-name "com.apple.audio.AUHostingService.arm64e")
 			(xpc-service-name "com.apple.audio.AudioConverterService.HighCapacity")
 			(xpc-service-name "com.apple.coreaudio.ADADatabaseXPCService")
-			(xpc-service-name "com.apple.internal.soundautoconfigservice")
 		))
 		(require-not (global-name "com.apple.system.notification_center"))
 		(require-not (global-name "com.apple.frontboard.systemappservices"))

 		(require-not (global-name "com.apple.diagnosticd"))
 		(require-not (xpc-service-name "com.apple.audio.AUCrashHandlerService"))
 		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
-		(require-not (xpc-service-name "com.apple.audio.AudioConverterService"))
+		(require-not (xpc-service-name "com.apple.internal.soundautoconfigservice"))
 		(require-not (global-name "com.apple.usernotifications.listener"))
 		(require-not (global-name "com.apple.mobileactivationd"))
 		(require-not (global-name "com.apple.carkit.dnd.service"))

 		(require-not (global-name "com.apple.SystemConfiguration.configd"))
 		(require-not (global-name "com.apple.coremedia.routingcontext.xpc"))
 		(require-not (global-name "com.apple.springboard.services"))
-		(require-not (xpc-service-name "com.apple.internal.aupbregistrarservice"))
-		(require-not (xpc-service-name "com.apple.siri.context.service"))
+		(require-not (xpc-service-name "com.apple.MFAAuthentication.MFAANetwork"))
+		(require-not (xpc-service-name "com.apple.audio.AudioConverterService"))
 		(require-not (global-name "com.apple.managedconfiguration.profiled.public"))
 		(require-not (global-name "com.apple.iapd.xpc"))
 		(require-not (global-name "com.apple.pluginkit.pkd"))

 		(require-not (global-name "com.apple.accessories.externalaccessory-server"))
 		(require-not (global-name "com.apple.coreduetd.context"))
 		(require-not (global-name "com.apple.mediaexperience.systemmediacastingcontroller.xpc"))
-		(require-not (xpc-service-name "com.apple.audio.AudioConverterService.Hardened"))
+		(require-not (xpc-service-name "com.apple.internal.aupbregistrarservice"))
 		(require-not (global-name "com.apple.diagd"))
 		(require-not (global-name "com.apple.medialibraryd.xpc"))
 		(require-not (global-name "com.apple.audio.AudioQueueServer"))

 		(require-not (global-name "com.apple.distributed_notifications@1v3-debug"))
 		(require-not (global-name "com.apple.wifip2pd"))
 		(require-not (global-name "com.apple.timesync.expositor"))
-		(require-not (global-name "com.apple.appprotectiond.read"))
+		(require-not (xpc-service-name "com.apple.audio.AudioConverterService.Hardened"))
 		(require-not (global-name "com.apple.PairingManager"))
 		(require-not (global-name "com.apple.cfprefsd.daemon"))
 		(require-not (global-name "com.apple.HearingModeService"))

 		(require-not (global-name "com.apple.containermanagerd.system"))
 		(require-not (global-name "com.apple.dmd.policy"))
 		(require-not (xpc-service-name "com.apple.CoreRepairCoreXPCService"))
-		(require-not (xpc-service-name "com.apple.MFAAuthentication.MFAANetwork"))
+		(require-not (xpc-service-name "com.apple.siri.context.service"))
 		(require-not (xpc-service-name "com.apple.speech.localspeechrecognition"))
 		(require-not (global-name "com.apple.mediaexperience.endpoint.xpc"))
 		(require-not (global-name "com.apple.lsd.open"))
 		(require-not (global-name "com.apple.coremedia.volumecontroller.xpc"))
 		(require-not (global-name "com.apple.audio.AURemoteIOServer"))
 		(require-not (global-name "com.apple.airplay.endpoint.xpc"))
+		(require-not (global-name "com.apple.appprotectiond.read"))
 		(require-not (global-name "com.apple.AudioAccessoryServices"))
 		(require-not (global-name "com.apple.AttentionAwareness"))
 		(require-not (system-attribute developer-mode))

 		task_swap_exception_ports
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_dyld_process_info_notify_register
 		task_create_identity_token
```
