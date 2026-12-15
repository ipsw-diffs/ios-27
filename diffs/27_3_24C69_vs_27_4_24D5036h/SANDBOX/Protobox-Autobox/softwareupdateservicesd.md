## softwareupdateservicesd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.iap2d.xpc"))
 		(require-not (global-name "com.apple.healthd.server"))
 		(require-not (global-name "com.apple.mobileassetd.v2"))
+		(require-not (global-name "com.apple.coremedia.videocodecd.compressionsession"))
 		(require-not (global-name "com.apple.lsd.mapdb"))
 		(require-not (global-name "com.apple.coreduetd.knowledge"))
 		(require-not (global-name "com.apple.trustd"))

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		thread_terminate
```
