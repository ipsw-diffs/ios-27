## liveactivitiesd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.carkit.service"))
 		(require-not (global-name "com.apple.runningboard"))
 		(require-not (global-name "com.apple.coremedia.endpointremotecontrolsession.xpc"))
+		(require-not (global-name "com.apple.identityservicesd.nsxpc"))
 		(require-not (global-name "com.apple.locationd.registration"))
 		(require-not (global-name "com.apple.donotdisturb.service"))
 		(require-not (global-name "com.apple.diagd"))

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		vm_copy
```
