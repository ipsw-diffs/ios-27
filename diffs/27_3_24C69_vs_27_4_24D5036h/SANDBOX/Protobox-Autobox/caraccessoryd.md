## caraccessoryd

> Group: ⬆️ Updated

```diff

 			(global-name "com.apple.iaptransportd.ExternalAccessory.distributednotification.server")
 		))
 		(require-not (global-name "com.apple.diagnosticd"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.system.libinfo.muser"))
 		(require-not (global-name "com.apple.spotlight.IndexAgent"))
 		(require-not (global-name "com.apple.carkit.app.service"))
```
