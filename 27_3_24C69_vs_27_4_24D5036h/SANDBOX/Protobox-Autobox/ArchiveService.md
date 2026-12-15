## ArchiveService

> Group: ⬆️ Updated

```diff

 		MSC_mach_reply_port
 		MSC_task_self_trap
 		MSC_host_self_trap
+		MSC_semaphore_signal_trap
+		MSC_semaphore_wait_trap
+		MSC_semaphore_timedwait_trap
 		MSC__kernelrpc_mach_port_guard_trap
 		MSC_mach_generate_activity_id
 		MSC_pid_for_task

 			task_get_special_port_from_user
 			task_set_special_port
 			semaphore_create
+			semaphore_destroy
 			task_map_corpse_info_64
 			task_create_identity_token
 			thread_info

 			mach_vm_copy
 			mach_vm_read_overwrite
 			mach_vm_map_external
+			mach_vm_remap_external
 			mach_vm_region_recurse
 			mach_vm_region
 			_mach_make_memory_entry
```
