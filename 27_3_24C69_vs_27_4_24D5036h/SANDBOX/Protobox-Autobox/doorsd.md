## doorsd

> Group: ⬆️ Updated

```diff

 		(global-name "com.apple.dt.testmanagerd.uiprocess")
 		(require-not (global-name "com.apple.fontservicesd"))
 		(require-not (global-name "com.apple.locationd.registration"))
+		(require-not (global-name "com.apple.ProgressReporting"))
 		(require-not (global-name "com.apple.mediaexperience.endpoint.xpc"))
 		(require-not (xpc-service-name "com.apple.intents.intents-helper"))
-		(require-not (global-name "com.apple.ProgressReporting"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )
```
