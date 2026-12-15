## soundanalysisd

> Group: ⬆️ Updated

```diff

 
 (deny ipc*)
 
+(deny ipc-posix-shm-read-data)
+(allow ipc-posix-shm-read-data
+	(require-any
+		(ipc-posix-name "apple.cfprefs.system.daemonv1")
+		(ipc-posix-name "apple.cfprefs.user.daemonv1")
+	)
+)
+
 (deny job-creation)
 
 (deny mach-issue-extension)

 		(require-not (global-name "com.apple.appleneuralengine"))
 		(require-not (global-name "com.apple.symptom_diagnostics"))
 		(require-not (global-name "com.apple.tailspind"))
+		(require-not (global-name "com.apple.system.notification_center"))
 		(require-not (global-name "com.apple.alwaysonexclaves"))
 		(require-not (global-name "com.apple.powerlog.plxpclogger.xpc"))
 		(require-not (global-name "com.apple.iokit.powerdxpc"))
+		(require-not (global-name "com.apple.tccd"))
+		(require-not (global-name "com.apple.soundanalysisd"))
 		(require-not (global-name "com.apple.coremedia.routediscoverer.xpc"))
 		(require-not (require-any
 			(global-name "com.apple.audio.isolated.client.service")

 		(require-not (xpc-service-name "com.apple.PerfPowerTelemetryClientRegistrationService"))
 		(require-not (global-name "com.apple.audio.AudioSession"))
 		(require-not (global-name "com.apple.cfprefsd.daemon.system"))
+		(require-not (global-name "com.apple.runningboard"))
 		(require-not (global-name "com.apple.FileCoordination"))
 		(require-not (global-name "com.apple.PowerManagement.control"))
 		(require-not (global-name "com.apple.audio.AudioQueueServer"))

 		(require-not (global-name "com.apple.identityservicesd.embedded.auth"))
 		(require-not (global-name "com.apple.coremedia.volumecontroller.xpc"))
 		(require-not (xpc-service-name "com.apple.internal.aupbregistrarservice"))
+		(require-not (xpc-service-name "com.apple.OSLogService"))
 		(require-not (global-name "com.apple.BTAudioHALPlugin.xpc"))
 		(require-not (system-attribute developer-mode))
 	)

 		SYS_write
 		SYS_open
 		SYS_close
+		SYS_unlink
+		SYS_chmod
 		SYS_getfsstat
 		SYS_getpid
 		SYS_getuid

 		SYS_getpeername
 		SYS_getsockname
 		SYS_access
+		SYS_fchflags
 		SYS_crossarch_trap
 		SYS_dup
+		SYS_pipe
 		SYS_getegid
 		SYS_sigaction
 		SYS_getgid

 		SYS_sigaltstack
 		SYS_ioctl
 		SYS_readlink
+		SYS_execve
 		SYS_umask
 		SYS_msync
 		SYS_munmap
 		SYS_mprotect
 		SYS_madvise
+		SYS_dup2
 		SYS_fcntl
 		SYS_fsync
 		SYS_socket

 		SYS_getrusage
 		SYS_readv
 		SYS_writev
+		SYS_fchown
+		SYS_fchmod
 		SYS_rename
 		SYS_flock
+		SYS_mkfifo
 		SYS_sendto
 		SYS_shutdown
 		SYS_socketpair
 		SYS_mkdir
+		SYS_rmdir
+		SYS_utimes
 		SYS_pread
 		SYS_pwrite
 		SYS_statfs

 		SYS_openat_dprotected_np
 		SYS_getattrlist
 		SYS_fsetattrlist
+		SYS_fgetxattr
+		SYS_fsetxattr
 		SYS_listxattr
+		SYS_flistxattr
 		SYS_fsctl
+		SYS_posix_spawn
+		SYS_ffsctl
 		SYS_shm_open
 		SYS_sysctlbyname
 		SYS_stat_extended
 		SYS_lstat_extended
 		SYS_fstat_extended
+		SYS_fchmod_extended
 		SYS_gettid
 		SYS_mkdir_extended
 		SYS_shared_region_check_np

 		SYS_guarded_kqueue_np
 		SYS_change_fdguard_np
 		SYS_proc_rlimit_control
+		SYS_getattrlistbulk
+		SYS_clonefileat
 		SYS_openat
+		SYS_renameat
 		SYS_faccessat
 		SYS_fstatat
 		SYS_fstatat64
+		SYS_unlinkat
 		SYS_mkdirat
 		SYS_bsdthread_ctl
 		SYS_thread_selfusage

 		MSC_mk_timer_create
 		MSC_mk_timer_destroy
 		MSC_mk_timer_arm
-		MSC_mk_timer_cancel)
+		MSC_mk_timer_cancel
+		MSC_iokit_user_client_trap)
 )
 
-(deny syscall-mig
-	(require-all
-		(require-not (kernel-mig-routine
-			host_info
-			host_get_io_master
-			host_get_clock_service
-			host_get_special_port
-			clock_get_time
-			mach_exception_raise
-			mach_exception_raise_state
-			mach_exception_raise_state_identity
-			io_iterator_next
-			io_registry_entry_from_path
-			io_service_close
-			io_connect_add_client
-			io_service_open_extended
-			io_connect_method
-			io_connect_async_method
-			io_connect_set_notification_port_64
-			io_service_add_interest_notification_64
-			io_registry_entry_get_registry_entry_id
-			io_server_version
-			io_service_get_matching_service_bin
-			io_service_get_matching_services_bin
-			io_service_add_notification_bin_64
-			io_registry_entry_get_property_bin_buf
-			mach_port_deallocate
-			mach_port_get_refs
-			mach_port_request_notification
-			mach_port_set_attributes
-			mach_port_get_context_from_user
-			mach_port_is_connection_for_service
-			task_threads_from_user
-			task_info_from_user
-			task_get_special_port_from_user
-			task_set_special_port
-			semaphore_create
-			semaphore_destroy
-			thread_terminate
-			thread_suspend
-			thread_policy_set
-			vm_remap_external
-			vm_reallocate
-			mach_vm_copy
-			mach_vm_map_external
-			mach_vm_remap_external
-			_mach_make_memory_entry
-			mach_vm_range_create
-			mach_vm_reallocate
-			mach_memory_entry_ownership
-			mach_voucher_attr_command
-			task_restartable_ranges_register
-			task_restartable_ranges_synchronize))
-		(require-any
-			(kernel-mig-routine mach_vm_region_recurse)
-			(kernel-mig-routine task_set_exc_guard_behavior)
-			(require-all
-				(require-not (kernel-mig-routine
-					host_info
-					host_get_clock_service
-					mach_exception_raise
-					mach_exception_raise_state
-					mach_exception_raise_state_identity
-					mach_port_get_context_from_user))
-				(require-not (kernel-mig-routine vm_remap_external))
-				(require-not (kernel-mig-routine task_restartable_ranges_register))
-				(require-not (kernel-mig-routine task_restartable_ranges_synchronize))
-				(require-not (kernel-mig-routine mach_vm_reallocate))
-				(require-not (kernel-mig-routine semaphore_create))
-				(require-not (kernel-mig-routine task_info_from_user))
-				(require-not (kernel-mig-routine io_service_open_extended))
-				(require-not (kernel-mig-routine vm_reallocate))
-			)
-		)
-	)
+(deny syscall-mig)
+(allow syscall-mig
+	(kernel-mig-routine
+		host_info
+		host_get_io_master
+		host_get_clock_service
+		host_get_special_port
+		clock_get_time
+		mach_exception_raise
+		mach_exception_raise_state
+		mach_exception_raise_state_identity
+		io_iterator_next
+		io_registry_entry_from_path
+		io_service_close
+		io_connect_add_client
+		io_service_open_extended
+		io_connect_method
+		io_connect_async_method
+		io_connect_set_notification_port_64
+		io_service_add_interest_notification_64
+		io_registry_entry_get_registry_entry_id
+		io_server_version
+		io_service_get_matching_service_bin
+		io_service_get_matching_services_bin
+		io_service_add_notification_bin_64
+		io_registry_entry_get_property_bin_buf
+		mach_port_deallocate
+		mach_port_get_refs
+		mach_port_request_notification
+		mach_port_set_attributes
+		mach_port_get_context_from_user
+		mach_port_is_connection_for_service
+		task_threads_from_user
+		task_info_from_user
+		task_get_special_port_from_user
+		task_set_special_port
+		semaphore_create
+		semaphore_destroy
+		task_set_exc_guard_behavior
+		thread_terminate
+		thread_suspend
+		thread_policy_set
+		vm_remap_external
+		vm_reallocate
+		mach_vm_copy
+		mach_vm_map_external
+		mach_vm_remap_external
+		mach_vm_region_recurse
+		_mach_make_memory_entry
+		mach_vm_range_create
+		mach_vm_reallocate
+		mach_memory_entry_ownership
+		mach_voucher_attr_command
+		task_restartable_ranges_register
+		task_restartable_ranges_synchronize)
 )
 
 (deny sysctl*

 		F_SETFD
 		F_GETFL
 		F_SETFL
+		F_PREALLOCATE
 		F_RDAHEAD
 		F_NOCACHE
 		F_GETPATH
 		F_GETPROTECTIONCLASS
+		F_SINGLE_WRITER
 		F_BARRIERFSYNC
 		F_ADDFILESIGS_RETURN
 		F_CHECK_LV)
```
