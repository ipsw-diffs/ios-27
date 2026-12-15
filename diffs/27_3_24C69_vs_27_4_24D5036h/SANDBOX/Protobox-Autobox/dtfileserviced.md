## dtfileserviced

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.coredevice.filesandbox"))
 		(require-not (global-name "com.apple.lsd.mapdb"))
 		(require-not (global-name "com.apple.diagnosticd"))
-		(require-not (global-name "com.apple.logd"))
 		(require-not (global-name "com.apple.cfprefsd.daemon.system"))
 		(require-not (global-name "com.apple.cfprefsd.daemon"))
+		(require-not (global-name "com.apple.logd"))
 		(require-not (global-name "com.apple.analyticsd"))
 		(require-not (global-name "com.apple.FileCoordination"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )

 		thread_create_from_user
 		semaphore_create
 		task_set_exc_guard_behavior
+		task_create_identity_token
 		vm_copy
 		vm_remap_external
 		mach_make_memory_entry_64
```
