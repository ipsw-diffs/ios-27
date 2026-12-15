## iapd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.lsd.icons"))
 		(require-not (global-name "com.apple.symptom_diagnostics"))
 		(require-not (global-name "com.apple.lsd.mapdb"))
+		(require-not (global-name "com.apple.system.notification_center"))
+		(require-not (global-name "com.apple.frontboard.systemappservices"))
 		(require-not (global-name "com.apple.mobile.keybagd.UserManager.xpc"))
 		(require-not (global-name "com.apple.xpc.amsengagementd"))
 		(require-not (global-name "com.apple.mobile.usermanagerd.xpc"))

 		(require-not (global-name "com.apple.lsd.open"))
 		(require-not (xpc-service-name "com.apple.MTLCompilerService"))
 		(require-not (global-name "com.apple.analyticsd"))
+		(require-not (global-name "com.apple.accessibility.AXBackBoardServer"))
 		(require-not (system-attribute developer-mode))
 	)
 )

 		SYS_open
 		SYS_close
 		SYS_unlink
+		SYS_chmod
+		SYS_chown
 		SYS_getfsstat
 		SYS_getpid
+		SYS_setuid
 		SYS_getuid
 		SYS_geteuid
 		SYS_recvmsg

 		SYS_munmap
 		SYS_mprotect
 		SYS_madvise
+		SYS_setitimer
 		SYS_fcntl
 		SYS_select
 		SYS_fsync

 		SYS_kdebug_trace_string
 		SYS_kdebug_trace64
 		SYS_kdebug_trace
+		SYS_setgid
 		SYS_sigreturn
 		SYS_stat
 		SYS_fstat

 		SYS_fsetxattr
 		SYS_listxattr
 		SYS_fsctl
+		SYS_posix_spawn
 		SYS_shm_open
 		SYS_sysctlbyname
 		SYS_stat_extended
```
