## audioaccessoryd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.usernotifications.usernotificationservice"))
 		(require-not (global-name "com.apple.runningboard"))
 		(require-not (global-name "com.apple.accessibility.MagnifierAngel.mach"))
+		(require-not (global-name "com.apple.identityservicesd.nsxpc"))
 		(require-not (global-name "com.apple.locationd.registration"))
 		(require-not (global-name "com.apple.PineBoardRiseServices"))
 		(require-not (global-name "com.apple.iohideventsystem"))

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		thread_terminate
```
