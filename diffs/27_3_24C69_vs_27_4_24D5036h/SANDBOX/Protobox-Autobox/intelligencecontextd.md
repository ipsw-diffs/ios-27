## intelligencecontextd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.perceptiond.peripheralSensing"))
 		(require-not (global-name "com.apple.diagnosticd"))
 		(require-not (global-name "com.apple.intelligenceflow.context"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.telephonyutilities.callservicesdaemon.callcapabilities"))
 		(require-not (global-name "com.apple.telephonyutilities.callservicesdaemon.callstatecontroller"))
 		(require-not (global-name "com.apple.siri.orchestration.capabilities"))

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
+		task_create_identity_token
 		thread_terminate
 		thread_suspend
 		thread_resume
```
