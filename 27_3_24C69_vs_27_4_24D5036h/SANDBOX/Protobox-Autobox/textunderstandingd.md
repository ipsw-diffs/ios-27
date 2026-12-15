## textunderstandingd

> Group: ⬆️ Updated

```diff

 		(require-not (xpc-service-name "com.apple.Gestures.tracing.service.xpc"))
 		(require-not (xpc-service-name "com.apple.textunderstandingd.uihelper"))
 		(require-not (global-name "com.apple.ExternalAccessory.distributednotification.server"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.CARenderServer"))
 		(require-not (global-name "com.apple.AppSSO.service-xpc"))
 		(require-not (system-attribute developer-mode))

 				host_info
 				host_get_io_master
 				host_get_clock_service
+				host_request_notification
 				host_get_special_port
 				clock_get_time
 				mach_exception_raise

 				task_set_special_port
 				semaphore_create
 				semaphore_destroy
+				task_policy_set
 				task_set_exc_guard_behavior
 				task_create_identity_token
 				task_register_hardened_exception_handler
```
