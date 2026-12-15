## nanoappregistryd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.cfprefsd.daemon.system"))
 		(require-not (global-name "com.apple.cfprefsd.daemon"))
 		(require-not (global-name "com.apple.FileCoordination"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )

 		SYS_kdebug_trace64
 		SYS_kdebug_trace
 		SYS_sigreturn
+		SYS_stat
+		SYS_fstat
+		SYS_lstat
 		SYS_pathconf
 		SYS_getrlimit
 		SYS_setrlimit

 		SYS_fsctl
 		SYS_shm_open
 		SYS_sysctlbyname
+		SYS_stat_extended
+		SYS_lstat_extended
+		SYS_fstat_extended
 		SYS_gettid
 		SYS_shared_region_check_np
 		SYS_psynch_mutexwait
```
