## dockaccessoryd

> Group: ⬆️ Updated

```diff

 		(require-not (xpc-service-name "com.apple.datamigrator"))
 		(require-not (global-name "com.apple.PowerManagement.control"))
 		(require-not (global-name "com.apple.FileCoordination"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )
```
