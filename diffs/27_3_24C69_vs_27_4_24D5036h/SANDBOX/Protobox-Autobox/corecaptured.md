## corecaptured

> Group: ⬆️ Updated

```diff

 	)
 )
 
+(deny ipc-posix-shm-write-data)
+(allow ipc-posix-shm-write-data
+	(ipc-posix-name "apple.cfprefs.user.daemonv1")
+)
+
 (deny job-creation)
 
 (deny mach-issue-extension)

 (with-filter (mac-policy-name "Sandbox")
 	(deny system-mac-syscall
 		(require-all
-			(require-not (mac-syscall-number 67))
 			(require-not (mac-syscall-number 6))
+			(require-not (mac-syscall-number 67))
 			(require-not (mac-syscall-number 4))
+			(require-not (mac-syscall-number 12))
 			(require-not (mac-syscall-number 2))
 		)
 	)
```
