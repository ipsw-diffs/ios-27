## PromotedContentJetService

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.erm.logging"))
 		(require-not (global-name "com.apple.ap.promotedcontent.supportinterface"))
 		(require-not (global-name "com.apple.amsservicesanalytics.xpc"))
+		(require-not (global-name "com.apple.fairplayd"))
 		(require-not (global-name "com.apple.servicesanalytics.xpc"))
 		(require-not (global-name "com.apple.nesessionmanager.content-filter"))
 		(require-not (global-name "com.apple.amsprivateidentifiers"))

 		semaphore_create
 		semaphore_destroy
 		task_set_exc_guard_behavior
+		task_create_identity_token
 		thread_terminate
 		thread_get_state_to_user
 		thread_suspend
```
