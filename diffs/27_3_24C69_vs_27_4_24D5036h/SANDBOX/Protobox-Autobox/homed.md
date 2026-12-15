## homed

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.private.corewifi-xpc"))
 		(require-not (global-name "com.apple.homehubd.manage"))
 		(require-not (global-name "com.apple.inputservice.keyboardui"))
+		(require-not (global-name "com.apple.coremedia.mediaplaybackd.assetdownloader.xpc"))
 		(require-not (global-name "com.apple.intelligentroutingd.xpc.media"))
 		(require-not (global-name "com.apple.commcenter.coretelephony.xpc"))
 		(require-not (global-name "com.apple.diagnosticd"))

 		(require-not (global-name "com.apple.audio.AudioUnitServer"))
 		(require-not (global-name "com.apple.iohideventsystem"))
 		(require-not (global-name "com.apple.private.corewifi.mobilewifi-xpc"))
+		(require-not (global-name "com.apple.FileCoordination"))
 		(require-not (xpc-service-name "com.apple.EnergyKitService"))
 		(require-not (global-name "com.apple.photoanalysisd"))
 		(require-not (global-name "com.apple.securityd.ckks"))

 		(require-not (global-name "com.apple.corefollowup.agent"))
 		(require-not (xpc-service-name "com.apple.WorkflowKit.BackgroundShortcutRunner"))
 		(require-not (global-name "com.apple.mediaanalysisd.homekitsession"))
+		(require-not (global-name "com.apple.mobilestoredemod"))
 		(require-not (global-name "com.apple.server.bluetooth.le.att.xpc"))
 		(require-not (global-name "com.apple.SecureBackupDaemon"))
 		(require-not (xpc-service-name "com.apple.StreamingUnzipService"))

 		SYS_sigpending
 		SYS_sigaltstack
 		SYS_ioctl
+		SYS_symlink
 		SYS_readlink
 		SYS_umask
 		SYS_msync

 		SYS_fstat
 		SYS_lstat
 		SYS_pathconf
+		SYS_fpathconf
 		SYS_getrlimit
 		SYS_setrlimit
 		SYS_mmap

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
+		task_policy_get
 		task_set_phys_footprint_limit
 		task_generate_corpse
 		task_set_exc_guard_behavior
```
