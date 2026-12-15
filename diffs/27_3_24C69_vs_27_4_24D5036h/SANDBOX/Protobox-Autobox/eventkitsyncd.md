## eventkitsyncd

> Group: ⬆️ Updated

```diff

 				(global-name "com.apple.dt.testmanagerd.uiprocess")
 				(require-not (global-name "com.apple.analyticsd"))
 				(require-not (global-name "com.apple.FileCoordination"))
+				(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 				(require-not (system-attribute developer-mode))
 			)
 			(require-all

 				(require-not (extension "com.apple.pluginkit.plugin-service"))
 				(require-not (global-name "com.apple.analyticsd"))
 				(require-not (global-name "com.apple.FileCoordination"))
+				(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 				(require-not (system-attribute developer-mode))
 			)
 		)
```
