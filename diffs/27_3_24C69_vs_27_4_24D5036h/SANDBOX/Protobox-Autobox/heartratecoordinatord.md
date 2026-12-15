## heartratecoordinatord

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.healthlited"))
 		(require-not (global-name "com.apple.PowerManagement.control"))
 		(require-not (xpc-service-name "com.apple.HeartRateCoordinator.RecordingService"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.AudioAccessoryServices"))
 		(require-not (system-attribute developer-mode))
 	)

 		host_info
 		host_get_io_master
 		host_get_clock_service
+		host_request_notification
 		host_get_special_port
 		mach_exception_raise
 		mach_exception_raise_state

 		task_set_special_port
 		semaphore_create
 		task_set_exc_guard_behavior
+		task_create_identity_token
 		thread_info
 		vm_copy
 		vm_remap_external
```
