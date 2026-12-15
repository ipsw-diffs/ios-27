## BundleComplicationMigrationService

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.contactsd"))
 		(require-not (global-name "com.apple.calaccessd"))
 		(require-not (global-name "com.apple.FileCoordination"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )
```
