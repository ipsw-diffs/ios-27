## fileindexerd

> Group: ⬆️ Updated

```diff

 		(require-not (xpc-service-name "com.apple.SetStoreUpdateService"))
 		(require-not (global-name "com.apple.FileCoordination"))
 		(require-not (global-name "com.apple.FSEvents"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		thread_info
```
