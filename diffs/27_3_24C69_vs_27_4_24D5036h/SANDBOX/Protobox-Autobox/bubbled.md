## bubbled

> Group: ⬆️ Updated

```diff

 	(require-all
 		(global-name "com.apple.dt.testmanagerd.uiprocess")
 		(require-not (global-name "com.apple.system.notification_center"))
+		(require-not (global-name "com.apple.powerlog.plxpclogger.xpc"))
+		(require-not (global-name "com.apple.mobile.keybagd.UserManager.xpc"))
+		(require-not (global-name "com.apple.diagnosticd"))
 		(require-not (global-name "com.apple.system.libinfo.muser"))
 		(require-not (require-any
 			(global-name "com.apple.FileProvider.usermanager.sync")

 			(global-name "com.apple.cloudd.usermanager.sync")
 			(global-name "com.apple.cloudphotod.syncstakeholder")
 			(global-name "com.apple.mailq.sync.xpc")
+			(global-name "com.apple.manageddeviceactivityd.usermanager.sync")
 			(global-name "com.apple.nsurlsessiond.usermanager.sync")
 			(global-name "com.apple.syncdefaultsd.usermanager.sync")
 		))
-		(require-not (global-name "com.apple.powerlog.plxpclogger.xpc"))
-		(require-not (global-name "com.apple.diagnosticd"))
-		(require-not (global-name "com.apple.mobile.keybagd.UserManager.xpc"))
 		(require-not (global-name "com.apple.logd"))
 		(require-not (system-attribute developer-mode))
 	)
```
