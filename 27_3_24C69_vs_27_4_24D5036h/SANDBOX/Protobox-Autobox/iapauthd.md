## iapauthd

> Group: ⬆️ Updated

```diff

 		(require-not (syscall-number
 			SYS_exit
 			SYS_open
+			SYS_close
 			SYS_getfsstat
 			SYS_getpid
 			SYS_getuid

 			SYS_sigpending
 			SYS_sigaltstack
 			SYS_umask
+			SYS_munmap
 			SYS_mprotect
 			SYS_fcntl
 			SYS_sigsuspend

 			SYS_openat
 			SYS_fstatat
 			SYS_fstatat64
+			SYS_persona
 			SYS_terminate_with_payload
 			SYS_abort_with_payload
 			SYS_os_fault_with_payload

 		MSC_mach_msg2_trap
 		MSC_thread_get_special_reply_port
 		MSC_host_create_mach_voucher_trap
+		MSC__kernelrpc_mach_port_type_trap
+		MSC__kernelrpc_mach_port_request_notification_trap
 		MSC_mach_timebase_info_trap)
 )
 

 			io_service_open_extended
 			mach_port_set_attributes
 			mach_port_get_context_from_user
+			mach_port_is_connection_for_service
 			task_info_from_user
 			task_get_special_port_from_user
 			task_set_special_port

 			vm_remap_external
 			vm_reallocate
 			mach_vm_map_external
+			_mach_make_memory_entry
 			mach_vm_range_create
 			mach_vm_reallocate
 			task_restartable_ranges_register
```
