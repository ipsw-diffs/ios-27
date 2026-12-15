## securityresearchdevice-init

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.logd.events"))
 		(require-not (global-name "com.apple.cfprefsd.daemon"))
 		(require-not (global-name "com.apple.logd"))
-		(require-not (global-name "com.apple.containermanagerd.system"))
 		(require-not (global-name "com.apple.analyticsd"))
+		(require-not (global-name "com.apple.containermanagerd.system"))
 		(require-not (global-name "com.apple.FileCoordination"))
 		(require-not (global-name "com.apple.AppSSO.service-xpc"))
 		(require-not (system-attribute developer-mode))

 			SYS_guarded_close_np
 			SYS_change_fdguard_np
 			SYS_proc_rlimit_control
+			SYS_connectx
 			SYS_getattrlistbulk
 			SYS_openat
 			SYS_openat_nocancel
```
