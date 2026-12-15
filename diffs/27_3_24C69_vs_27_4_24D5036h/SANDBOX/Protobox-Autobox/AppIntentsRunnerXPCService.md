## AppIntentsRunnerXPCService

> Group: ⬆️ Updated

```diff

 			task_get_special_port_from_user
 			task_set_special_port
 			semaphore_create
+			semaphore_destroy
 			task_create_identity_token
 			thread_info
 			vm_copy

 (allow system-fcntl
 	(fcntl-command
 		F_GETFL
+		F_RDADVISE
 		F_GETPATH
 		F_GETPROTECTIONCLASS
 		F_OFD_GETLK
```
