## corerepaird

> Group: ⬆️ Updated

```diff

 	)
 )
 
+(deny ipc-posix-shm-write-data)
+(allow ipc-posix-shm-write-data
+	(ipc-posix-name "apple.cfprefs.user.daemonv1")
+)
+
 (deny mach-issue-extension)
 
 (deny mach-lookup

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		thread_info
 		thread_policy
```
