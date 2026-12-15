## MIBULoopbackServerHelper

> Group: ⬆️ Updated

```diff

 
 (deny ipc-posix-shm-read-data)
 (allow ipc-posix-shm-read-data
-	(ipc-posix-name "apple.shm.notification_center")
+	(require-any
+		(ipc-posix-name "apple.cfprefs.user.daemonv1")
+		(ipc-posix-name "apple.shm.notification_center")
+	)
 )
 
 (deny ipc-posix-shm-write-data)

 	(require-all
 		(global-name "com.apple.dt.testmanagerd.uiprocess")
 		(require-not (global-name "com.apple.system.notification_center"))
-		(require-not (global-name "com.apple.diagnosticd"))
 		(require-not (global-name "com.apple.logd"))
+		(require-not (global-name "com.apple.diagnosticd"))
+		(require-not (global-name "com.apple.cfprefsd.daemon.system"))
 		(require-not (global-name "com.apple.cfprefsd.daemon"))
 		(require-not (system-attribute developer-mode))
 	)
```
