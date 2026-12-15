## healthappd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.erm.logging"))
 		(require-not (global-name "com.apple.corepersonalization.server.memory"))
 		(require-not (global-name "com.apple.iapd.xpc"))
+		(require-not (global-name "com.apple.healthchatd"))
 		(require-not (global-name "com.apple.fontservicesd"))
 		(require-not (global-name "com.apple.modelcatalog.catalog"))
 		(require-not (global-name "com.apple.locationd.synchronous"))

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		thread_policy
```
