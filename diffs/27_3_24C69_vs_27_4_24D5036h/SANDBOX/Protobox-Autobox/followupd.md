## followupd

> Group: ⬆️ Updated

```diff

 		SYS_getuid
 		SYS_geteuid
 		SYS_access
+		SYS_fchflags
 		SYS_crossarch_trap
 		SYS_dup
 		SYS_getegid

 		SYS_gettimeofday
 		SYS_readv
 		SYS_writev
+		SYS_fchown
 		SYS_fchmod
 		SYS_sendto
 		SYS_mkdir

 		SYS_openat_dprotected_np
 		SYS_getattrlist
 		SYS_fgetattrlist
+		SYS_fsetattrlist
 		SYS_getxattr
+		SYS_fgetxattr
+		SYS_listxattr
+		SYS_flistxattr
 		SYS_fsctl
+		SYS_ffsctl
 		SYS_shm_open
 		SYS_sem_open
 		SYS_sem_close

 		SYS_stat_extended
 		SYS_lstat_extended
 		SYS_fstat_extended
+		SYS_fchmod_extended
 		SYS_gettid
 		SYS_mkdir_extended
 		SYS_shared_region_check_np

 		SYS_guarded_open_np
 		SYS_guarded_close_np
 		SYS_proc_rlimit_control
+		SYS_clonefileat
 		SYS_openat
 		SYS_fstatat
 		SYS_fstatat64

 		F_SETFD
 		F_GETFL
 		F_SETLKW
+		F_PREALLOCATE
+		F_NOCACHE
 		F_GETPATH
 		F_GETPROTECTIONCLASS
 		F_SETPROTECTIONCLASS
+		F_SINGLE_WRITER
 		F_OFD_SETLK
 		F_OFD_GETLK
 		F_SETCONFINED

 			(require-not (mac-syscall-number 7))
 			(require-not (mac-syscall-number 67))
 			(require-not (mac-syscall-number 6))
+			(require-not (mac-syscall-number 5))
 			(require-not (mac-syscall-number 4))
 			(require-not (mac-syscall-number 2))
 		)
```
