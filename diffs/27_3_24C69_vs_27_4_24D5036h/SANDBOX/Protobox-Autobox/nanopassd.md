## nanopassd

> Group: ⬆️ Updated

```diff

 
 (deny ipc*)
 
+(deny ipc-posix-shm-read-data)
+(allow ipc-posix-shm-read-data
+	(ipc-posix-name "apple.cfprefs.user.daemonv1")
+)
+
 (deny job-creation)
 
 (deny mach-issue-extension)

 		(require-not (global-name "com.apple.nanoprefsync"))
 		(require-not (global-name "com.apple.trustd"))
 		(require-not (global-name "com.apple.ak.auth.xpc"))
+		(require-not (global-name "com.apple.system.notification_center"))
 		(require-not (global-name "com.apple.nearbyd.xpc.nearbyinteraction"))
 		(require-not (global-name "com.apple.powerlog.plxpclogger.xpc"))
 		(require-not (global-name "com.apple.relevanced.AssertionService"))

 		(require-not (global-name "com.apple.carousel.connectionstatusservice"))
 		(require-not (global-name "com.apple.passd.payment"))
 		(require-not (global-name "com.apple.locationd.synchronous"))
+		(require-not (global-name "com.apple.cfprefsd.daemon.system"))
 		(require-not (require-any
 			(global-name "com.apple.idcredd.biometrics.xpc")
 			(global-name "com.apple.idcredd.storage.xpc")

 		SYS_fstat64
 		SYS_lstat64
 		SYS_getdirentries64
+		SYS_statfs64
 		SYS_fstatfs64
 		SYS_getfsstat64
 		SYS___pthread_chdir

 		SYS_kevent_id
 		SYS___mac_syscall
 		SYS_read_nocancel
+		SYS_write_nocancel
 		SYS_open_nocancel
+		SYS_close_nocancel
 		SYS_fcntl_nocancel
 		SYS_pread_nocancel
 		SYS_fsgetpath
```
