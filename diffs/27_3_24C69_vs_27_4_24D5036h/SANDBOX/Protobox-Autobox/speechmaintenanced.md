## speechmaintenanced

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.PowerManagement.control"))
 		(require-not (global-name "com.apple.speechmaintenanced"))
 		(require-not (global-name "com.apple.securityd"))
+		(require-not (global-name "com.apple.audio.AudioComponentRegistrar"))
 		(require-not (global-name "com.apple.siri.analytics.assistant"))
 		(require-not (global-name "com.apple.backboard.hid.services"))
 		(require-not (global-name "com.apple.assistant.analytics"))

 			SYS_terminate_with_payload
 			SYS_abort_with_payload
 			SYS_os_fault_with_payload
+			SYS_kqueue_workloop_ctl
 			SYS_memorystatus_available_memory
 			SYS_preadv
 			SYS_pwritev

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		thread_terminate

 		F_NOCACHE
 		F_GETPATH
 		F_GETPROTECTIONCLASS
+		F_SETPROTECTIONCLASS
 		F_DUPFD_CLOEXEC
 		F_BARRIERFSYNC
 		F_OFD_GETLK
```
