## aonsensed

> Group: ⬆️ Updated

```diff

 		(require-not (xpc-service-name "com.apple.MTLCompilerService"))
 		(require-not (xpc-service-name "com.apple.AppleDeviceQueryService"))
 		(require-not (global-name "com.apple.FSEvents"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )

 		thread_create_from_user
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		thread_info
 		thread_policy
```
