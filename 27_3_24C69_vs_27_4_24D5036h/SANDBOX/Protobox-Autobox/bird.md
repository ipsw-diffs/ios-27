## bird

> Group: ⬆️ Updated

```diff

 			(require-all
 				(global-name "com.apple.dt.testmanagerd.uiprocess")
 				(require-not (global-name "com.apple.FSEvents"))
+				(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 				(require-not (system-attribute developer-mode))
 			)
 			(require-all

 				(require-not (xpc-service-name "com.apple.SetStoreUpdateService"))
 				(require-not (extension "com.apple.pluginkit.plugin-service"))
 				(require-not (global-name "com.apple.FSEvents"))
+				(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 				(require-not (system-attribute developer-mode))
 			)
 		)
```
