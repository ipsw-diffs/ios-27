## mobilerepaird

> Group: ⬆️ Updated

```diff

 			(global-name "com.apple.corerepair.diagnostics")
 			(global-name "com.apple.corerepair.intentControl")
 			(global-name "com.apple.corerepair.preflightControl")
-			(global-name "com.apple.mobilerepair.shipmode")
 			(global-name "com.apple.private.corerepair.diagnostics-delegate")
 		))
 		(require-not (global-name "com.apple.lsd.mapdb"))

 		(require-not (xpc-service-name "com.apple.ImageIOXPCService"))
 		(require-not (global-name "com.apple.devicedatareset.DeviceDataResetService"))
 		(require-not (global-name "com.apple.logd.events"))
-		(require-not (xpc-service-name "com.apple.ZhuGeService"))
+		(require-not (global-name "com.apple.mobilerepair.shipmode"))
 		(require-not (global-name "com.apple.cfprefsd.daemon"))
-		(require-not (global-name "com.apple.lsd.open"))
+		(require-not (xpc-service-name "com.apple.ZhuGeService"))
 		(require-not (global-name "com.apple.debug.telemetry"))
 		(require-not (global-name "com.apple.system.logger"))
 		(require-not (global-name "com.apple.datamigrator"))

 		(require-not (global-name "com.apple.logd"))
 		(require-not (global-name "com.apple.analyticsd"))
 		(require-not (global-name "com.apple.containermanagerd.system"))
+		(require-not (global-name "com.apple.lsd.open"))
 		(require-not (global-name "com.apple.AppSSO.service-xpc"))
 		(require-not (system-attribute developer-mode))
 	)
```
