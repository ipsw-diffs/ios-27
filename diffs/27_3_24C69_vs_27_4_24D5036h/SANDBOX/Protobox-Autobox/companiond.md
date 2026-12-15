## companiond

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.bluetooth.xpc"))
 		(require-not (global-name "com.apple.diagnosticd"))
 		(require-not (global-name "com.apple.CompanionUIService.xpc"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.usernotifications.listener"))
 		(require-not (global-name "com.apple.system.libinfo.muser"))
 		(require-not (global-name "com.apple.telephonyutilities.callservicesdaemon.callcapabilities"))

 		(require-not (global-name "com.apple.runningboard"))
 		(require-not (global-name "com.apple.locationd.registration"))
 		(require-not (global-name "com.apple.PineBoardRiseServices"))
+		(require-not (global-name "com.apple.FileCoordination"))
 		(require-not (global-name "com.apple.PointerUI.pointeruid.service"))
 		(require-not (global-name "com.apple.ServicesPaymentAngel"))
 		(require-not (global-name "com.apple.homed.xpc"))

 		SYS_fgetattrlist
 		SYS_fsetattrlist
 		SYS_setxattr
+		SYS_fsetxattr
 		SYS_listxattr
 		SYS_fsctl
 		SYS_shm_open
```
