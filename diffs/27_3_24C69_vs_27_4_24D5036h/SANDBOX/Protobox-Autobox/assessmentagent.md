## assessmentagent

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.mediaremoted.xpc"))
 		(require-not (global-name "com.apple.nesessionmanager.flow-divert-token"))
 		(require-not (global-name "com.apple.runningboard"))
+		(require-not (global-name "com.apple.FileCoordination"))
 		(require-not (global-name "com.apple.managedconfiguration.profiled"))
 		(require-not (global-name "com.apple.cfprefsd.daemon"))
 		(require-not (global-name "com.apple.nesessionmanager"))

 		SYS_sigsuspend
 		SYS_readv
 		SYS_writev
+		SYS_rename
 		SYS_sendto
 		SYS_mkdir
 		SYS_rmdir
```
