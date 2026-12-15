## Spotlight

> Group: ⬆️ Updated

```diff

 
 (deny ipc*)
 
+(deny ipc-posix-sem-create)
+(allow ipc-posix-sem-create
+	(ipc-posix-name "keyboard-flush.boot")
+)
+
 (deny ipc-posix-sem-open)
 (allow ipc-posix-sem-open
-	(ipc-posix-name "hangtelemetryd.onceatboot")
+	(require-any
+		(ipc-posix-name "hangtelemetryd.onceatboot")
+		(ipc-posix-name "keyboard-flush.boot")
+	)
 )
 
 (deny ipc-posix-shm-read-data)

 		(require-not (global-name "com.apple.securityd"))
 		(require-not (global-name "com.apple.findmy.findmylocate.fenceservice"))
 		(require-not (global-name "com.apple.coremedia.mediaplaybackd.videotarget.xpc"))
+		(require-not (global-name "com.apple.GSSCred"))
 		(require-not (global-name "com.apple.proactive.appDirectory"))
 		(require-not (global-name "com.apple.logd.events"))
 		(require-not (global-name "com.apple.calaccessd"))

 		SYS_write
 		SYS_open
 		SYS_close
+		SYS_wait4
 		SYS_link
 		SYS_unlink
 		SYS_fchdir

 		SYS_write_nocancel
 		SYS_open_nocancel
 		SYS_close_nocancel
+		SYS_wait4_nocancel
 		SYS_sendmsg_nocancel
 		SYS_recvfrom_nocancel
 		SYS_fcntl_nocancel

 				task_set_special_port
 				semaphore_create
 				semaphore_destroy
+				task_policy_set
 				task_inspect
 				task_set_exc_guard_behavior
 				task_create_identity_token
```
