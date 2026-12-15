## swiftuitraced

> Group: ⬆️ Updated

```diff

 			SYS_readv
 			SYS_sendto
 			SYS_mkdir
+			SYS_gethostuuid
 			SYS_pread
 			SYS_statfs
 			SYS_fstatfs
 			SYS_csops
+			SYS_csops_audittoken
 			SYS_kdebug_typefilter
 			SYS_kdebug_trace_string
 			SYS_kdebug_trace64

 			SYS_bsdthread_ctl
 			SYS_persona
 			SYS_getentropy
+			SYS___nexus_open
+			SYS___nexus_register
+			SYS___nexus_deregister
+			SYS___nexus_create
+			SYS___nexus_destroy
+			SYS___nexus_set_opt
+			SYS___channel_open
+			SYS___channel_get_info
+			SYS___channel_sync
 			SYS_ulock_wait
 			SYS_ulock_wake
 			SYS_fclonefileat

 		MSC_mach_reply_port
 		MSC_task_self_trap
 		MSC_host_self_trap
+		MSC_semaphore_signal_trap
+		MSC_semaphore_wait_trap
 		MSC__kernelrpc_mach_port_guard_trap
 		MSC_mach_generate_activity_id
 		MSC_mach_msg2_trap

 	(require-all
 		(require-not (kernel-mig-routine
 			host_info
+			host_get_io_master
 			host_get_clock_service
 			host_get_special_port
 			clock_get_time
 			mach_exception_raise
 			mach_exception_raise_state
 			mach_exception_raise_state_identity
+			io_iterator_next
+			io_registry_entry_get_child_iterator
 			io_service_open_extended
+			io_service_get_matching_service
+			io_server_version
+			io_service_get_matching_service_bin
+			io_registry_entry_get_properties_bin_buf
 			mach_port_request_notification
 			mach_port_set_attributes
 			mach_port_get_context_from_user

 			task_get_special_port_from_user
 			task_set_special_port
 			semaphore_create
+			semaphore_destroy
 			vm_remap_external
 			mach_make_memory_entry_64
 			vm_reallocate
```
