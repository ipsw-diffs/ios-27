## migrationd

> Group: ⬆️ Updated

```diff

 		(require-any
 			(require-all
 				(global-name "com.apple.dt.testmanagerd.uiprocess")
+				(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 				(require-not (global-name "com.apple.CallHistorySyncHelper"))
 				(require-not (global-name "com.apple.CARenderServer"))
 				(require-not (global-name "com.apple.AppSSO.service-xpc"))

 				(xpc-service-name "*")
 				(global-name "com.apple.dt.testmanagerd.uiprocess")
 				(require-not (extension "com.apple.pluginkit.plugin-service"))
+				(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 				(require-not (global-name "com.apple.CallHistorySyncHelper"))
 				(require-not (global-name "com.apple.CARenderServer"))
 				(require-not (global-name "com.apple.AppSSO.service-xpc"))
```
