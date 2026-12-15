## diagnosticextensionsd

> Group: ⬆️ Updated

```diff

 			(require-all
 				(global-name "com.apple.dt.testmanagerd.uiprocess")
 				(require-not (global-name "com.apple.FileCoordination"))
+				(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 				(require-not (global-name "com.apple.CARenderServer"))
 				(require-not (system-attribute developer-mode))
 			)

 				(global-name "com.apple.dt.testmanagerd.uiprocess")
 				(require-not (extension "com.apple.pluginkit.plugin-service"))
 				(require-not (global-name "com.apple.FileCoordination"))
+				(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 				(require-not (global-name "com.apple.CARenderServer"))
 				(require-not (system-attribute developer-mode))
 			)

 		semaphore_create
 		semaphore_destroy
 		task_set_exc_guard_behavior
+		task_create_identity_token
 		thread_get_state_to_user
 		thread_info
 		thread_policy
```
