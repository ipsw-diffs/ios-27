## momentslited

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.cloudd"))
 		(require-not (global-name "com.apple.debug.telemetry"))
 		(require-not (global-name "com.apple.SystemConfiguration.configd"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )

 		task_set_special_port
 		semaphore_create
 		task_set_exc_guard_behavior
+		task_create_identity_token
 		thread_info
 		vm_remap_external
 		vm_reallocate
```
