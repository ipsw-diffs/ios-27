## cameraispd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.cfprefsd.daemon.system"))
 		(require-not (global-name "com.apple.locationd.registration"))
 		(require-not (global-name "com.apple.iohideventsystem"))
+		(require-not (global-name "com.apple.cameraispd"))
 		(require-not (global-name "com.apple.gpumemd.source"))
 		(require-not (global-name "com.apple.logd.events"))
 		(require-not (global-name "com.apple.cfprefsd.daemon"))

 (allow syscall-unix
 	(syscall-number
 		SYS_exit
+		SYS_fork
 		SYS_read
 		SYS_write
 		SYS_open
 		SYS_close
 		SYS_wait4
 		SYS_unlink
+		SYS_chmod
+		SYS_chown
 		SYS_getfsstat
 		SYS_getpid
 		SYS_getuid

 		SYS_munmap
 		SYS_mprotect
 		SYS_madvise
+		SYS_setitimer
 		SYS_dup2
 		SYS_fcntl
 		SYS_fsync

 		mach_port_set_attributes
 		mach_port_get_context_from_user
 		mach_port_is_connection_for_service
+		mach_ports_register
 		task_info_from_user
 		task_get_special_port_from_user
 		task_set_special_port
```
