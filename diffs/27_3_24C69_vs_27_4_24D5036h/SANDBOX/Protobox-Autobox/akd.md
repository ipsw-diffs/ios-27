## akd

> Group: ⬆️ Updated

```diff

 	(require-any
 		(ipc-posix-name "apple.cfprefs.system.daemonv1")
 		(ipc-posix-name "apple.cfprefs.user.daemonv1")
+		(ipc-posix-name "apple.shm.notification_center")
 	)
 )
 

 			(global-name "com.apple.appleidsetupd.proximityrepair.authkit.xpc")
 			(global-name "com.apple.appleidsetupd.proximityrepair.xpc")
 		))
+		(require-not (global-name "com.apple.nano.nanoregistry.paireddeviceregistry"))
 		(require-not (global-name "com.apple.system.notification_center"))
 		(require-not (global-name "com.apple.absd"))
 		(require-not (global-name "com.apple.mobile.keybagd.UserManager.xpc"))

 		(require-not (global-name "com.apple.nfcd.hwmanager"))
 		(require-not (global-name "com.apple.runningboard"))
 		(require-not (global-name "com.apple.AuthenticationServicesCore.AuthenticationServicesAgent"))
+		(require-not (global-name "com.apple.cfnetwork.cfnetworkagent"))
 		(require-not (global-name "com.apple.asd.scoring"))
 		(require-not (global-name "com.apple.dnssd.service"))
 		(require-not (global-name "com.apple.FileCoordination"))
```
