## healthd

> Group: ⬆️ Updated

```diff

 			(global-name "com.apple.coreaudio.adam.hae.notification")
 			(global-name "com.apple.depth.divingd")
 			(global-name "com.apple.healthappd")
-			(global-name "com.apple.healthchatd")
 			(global-name "com.apple.internal.cognitionhealthd")
 			(global-name "com.apple.locationd.smoother")
 			(global-name "com.apple.schooltime.schedule")

 		(require-not (xpc-service-name "com.apple.datamigrator"))
 		(require-not (global-name "com.apple.pluginkit.pkd"))
 		(require-not (global-name "com.apple.systemstatus.publisher"))
-		(require-not (xpc-service-name "com.apple.SetStoreUpdateService"))
+		(require-not (global-name "com.apple.healthchatd"))
 		(require-not (global-name "com.apple.healthrecordsd"))
 		(require-not (global-name "com.apple.cfprefsd.daemon.system"))
 		(require-not (global-name "com.apple.contacts.poster.api"))
-		(require-not (global-name "com.apple.appprotectiond.read"))
-		(require-not (global-name "com.apple.calaccessd"))
+		(require-not (xpc-service-name "com.apple.MTLCompilerService"))
+		(require-not (xpc-service-name "com.apple.SetStoreUpdateService"))
 		(require-not (global-name "com.apple.nfcd.hwmanager"))
 		(require-not (global-name "com.apple.usernotifications.usernotificationservice"))
 		(require-not (global-name "com.apple.runningboard"))
-		(require-not (global-name "com.apple.lsd.open"))
+		(require-not (global-name "com.apple.appprotectiond.read"))
 		(require-not (global-name "com.apple.heartratecoordinatord.requestor"))
 		(require-not (global-name "com.apple.donotdisturb.service"))
 		(require-not (global-name "com.apple.healthlited"))
 		(require-not (global-name "com.apple.corefollowup.agent"))
-		(require-not (xpc-service-name "com.apple.health.records"))
+		(require-not (global-name "com.apple.calaccessd"))
 		(require-not (global-name "com.apple.Carousel.CSLSBackgroundTaskRequestService"))
 		(require-not (global-name "com.apple.server.bluetooth.le.att.xpc"))
 		(require-not (global-name "com.apple.carousel.backlightxpc"))
-		(require-not (global-name "com.apple.misagent"))
+		(require-not (xpc-service-name "com.apple.health.records"))
 		(require-not (global-name "com.apple.siriknowledged.koa.donate"))
 		(require-not (global-name "com.apple.diagd"))
 		(require-not (global-name "com.apple.xpc.activity.unmanaged"))
 		(require-not (global-name "com.apple.siri.external_request"))
-		(require-not (xpc-service-name "com.apple.MTLCompilerService"))
+		(require-not (global-name "com.apple.lsd.open"))
 		(require-not (global-name "com.apple.diagnosticpipeline.service"))
 		(require-not (global-name "com.apple.triald.namespace-management"))
 		(require-not (global-name "com.apple.gpumemd.source"))

 		(require-not (global-name "com.apple.analyticsd"))
 		(require-not (global-name "com.apple.identityservicesd.embedded.auth"))
 		(require-not (global-name "com.apple.containermanagerd.system"))
+		(require-not (global-name "com.apple.misagent"))
 		(require-not (system-attribute developer-mode))
 	)
 )

 		SYS_open_dprotected_np
 		SYS_openat_dprotected_np
 		SYS_getattrlist
+		SYS_setattrlist
 		SYS_fgetattrlist
 		SYS_fsetattrlist
 		SYS_fgetxattr
```
