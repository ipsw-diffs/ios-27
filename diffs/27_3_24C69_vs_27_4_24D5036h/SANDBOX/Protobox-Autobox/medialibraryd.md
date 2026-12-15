## medialibraryd

> Group: ⬆️ Updated

```diff

 	(require-any
 		(ipc-posix-name "apple.cfprefs.system.daemonv1")
 		(ipc-posix-name "apple.cfprefs.user.daemonv1")
+		(ipc-posix-name "apple.shm.notification_center")
 	)
 )
 

 		SYS_access
 		SYS_crossarch_trap
 		SYS_dup
+		SYS_pipe
 		SYS_getegid
 		SYS_sigaction
 		SYS_getgid

 	(deny system-mac-syscall
 		(require-all
 			(require-not (mac-syscall-number 6))
+			(require-not (mac-syscall-number 5))
 			(require-not (mac-syscall-number 4))
 			(require-not (mac-syscall-number 67))
 			(require-not (mac-syscall-number 2))
```
