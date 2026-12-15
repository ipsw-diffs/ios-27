## financed

> Group: ⬆️ Updated

```diff

 			(require-all
 				(global-name "com.apple.dt.testmanagerd.uiprocess")
 				(require-not (global-name "com.apple.DiskArbitration.diskarbitrationd"))
-				(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 				(require-not (global-name "com.apple.CoreAuthentication.daemon"))
+				(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 				(require-not (global-name "com.apple.CompanionLink"))
 				(require-not (global-name "com.apple.CARenderServer"))
 				(require-not (system-attribute developer-mode))

 				(global-name "com.apple.dt.testmanagerd.uiprocess")
 				(require-not (extension "com.apple.pluginkit.plugin-service"))
 				(require-not (global-name "com.apple.DiskArbitration.diskarbitrationd"))
-				(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 				(require-not (global-name "com.apple.CoreAuthentication.daemon"))
+				(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 				(require-not (global-name "com.apple.CompanionLink"))
 				(require-not (global-name "com.apple.CARenderServer"))
 				(require-not (system-attribute developer-mode))

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		thread_terminate
```
