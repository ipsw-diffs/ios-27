## ClarityBoard

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.diagnosticd"))
 		(require-not (global-name "com.apple.ak.anisette.xpc"))
 		(require-not (global-name "com.apple.server.bluetooth.general.xpc"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.siri.audiopowerupdate.xpc"))
 		(require-not (require-any
 			(global-name "com.apple.appprotectiond.extensioninfo")

 		(require-not (global-name "com.apple.siri.activation.service"))
 		(require-not (global-name "com.apple.siri.orchestration.capabilities"))
 		(require-not (global-name "com.apple.fairplayd.versioned"))
+		(require-not (global-name "com.apple.StatusKit.subscribe"))
 		(require-not (global-name "com.apple.biome.compute.source.user"))
 		(require-not (global-name "com.apple.carkit.app.service"))
 		(require-not (global-name "com.apple.distributed_notifications@1v3"))

 		(require-not (global-name "com.apple.corefollowup.agent"))
 		(require-not (global-name "com.apple.DragUI.druid.source"))
 		(require-not (global-name "com.apple.siri.uaf.service"))
+		(require-not (global-name "com.apple.siri.tether"))
 		(require-not (global-name "com.apple.SystemConfiguration.NetworkInformation"))
 		(require-not (global-name "com.apple.CarPlayApp.status-bar-service"))
 		(require-not (global-name "com.apple.accessories.externalaccessory-server"))

 		(require-not (global-name "com.apple.rti-stagertool"))
 		(require-not (global-name "com.apple.iphone.axserver-systemwide"))
 		(require-not (global-name "com.apple.imagent.embedded.auth"))
+		(require-not (require-any
+			(global-name "com.apple.PointerUI.pointeruid.service-launching")
+			(global-name "com.apple.assistant.crossdevice.election.service")
+			(global-name "com.apple.assistant.domain.system.service")
+			(global-name "com.apple.bulletinboard.dataproviderconnection")
+			(global-name "com.apple.pegasus")
+			(global-name "com.apple.usernotifications.coreservice")
+			(global-name "com.apple.usernotificationsvendor.listener")
+		))
 		(require-not (global-name "com.apple.audio.AudioQueueServer"))
 		(require-not (global-name "com.apple.mediaanalysisd.service.public"))
 		(require-not (global-name "com.apple.hangtracermonitor"))

 		(require-not (global-name "com.apple.quicklook.ThumbnailsAgent"))
 		(require-not (global-name "com.apple.contactsd"))
 		(require-not (global-name "com.apple.swiftuitracingsupport.xpc"))
-		(require-not (require-any
-			(global-name "com.apple.PointerUI.pointeruid.service-launching")
-			(global-name "com.apple.assistant.crossdevice.election.service")
-			(global-name "com.apple.assistant.domain.system.service")
-			(global-name "com.apple.bulletinboard.dataproviderconnection")
-			(global-name "com.apple.pegasus")
-			(global-name "com.apple.siri.tether")
-			(global-name "com.apple.usernotifications.coreservice")
-			(global-name "com.apple.usernotificationsvendor.listener")
-		))
 		(require-not (global-name "com.apple.spotlight.IndexDelegateAgent"))
 		(require-not (global-name "com.apple.appprotectiond.read"))
 		(require-not (local-name "com.apple.iphone.axserver"))
```
