## appmanagedfeaturesd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.adid"))
 		(require-not (global-name "com.apple.icloud.findmydeviced"))
 		(require-not (global-name "com.apple.FileCoordination"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )

 		semaphore_create
 		semaphore_destroy
 		task_set_exc_guard_behavior
+		task_create_identity_token
 		thread_policy
 		vm_remap_external
 		vm_reallocate
```
