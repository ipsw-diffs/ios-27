## postersyncd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.contactsd"))
 		(require-not (global-name "com.apple.SystemConfiguration.configd"))
 		(require-not (global-name "com.apple.FileCoordination"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )

 		semaphore_create
 		semaphore_destroy
 		task_set_exc_guard_behavior
+		task_create_identity_token
 		thread_info
 		vm_remap_external
 		mach_make_memory_entry_64
```
