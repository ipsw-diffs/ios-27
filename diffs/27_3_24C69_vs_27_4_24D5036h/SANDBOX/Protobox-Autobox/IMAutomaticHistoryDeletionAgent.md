## IMAutomaticHistoryDeletionAgent

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.lsd.open"))
 		(require-not (xpc-service-name "com.apple.ImageIOXPCService"))
 		(require-not (xpc-service-name "com.apple.imdpersistence.IMDPersistenceAgent"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.CARenderServer"))
 		(require-not (global-name "com.apple.AppSSO.service-xpc"))
 		(require-not (global-name "com.apple.ABDatabaseDoctor"))

 		task_get_special_port_from_user
 		task_set_special_port
 		semaphore_create
+		task_policy_set
 		task_set_exc_guard_behavior
 		vm_remap_external
 		vm_reallocate
```
