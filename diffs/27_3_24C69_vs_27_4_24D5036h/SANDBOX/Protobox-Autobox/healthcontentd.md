## healthcontentd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.coremedia.mediaplaybackd.sandboxserver.xpc"))
 		(require-not (global-name "com.apple.coremedia.mediaplaybackd.asset.xpc"))
 		(require-not (global-name "com.apple.xpc.amsengagementd"))
+		(require-not (global-name "com.apple.coremedia.asset.xpc"))
 		(require-not (global-name "com.apple.timed.xpc"))
 		(require-not (global-name "com.apple.fairplayd.versioned"))
 		(require-not (global-name "com.apple.coremedia.figcontentkeyboss.xpc"))

 			SYS_flistxattr
 			SYS_fsctl
 			SYS_sysctlbyname
+			SYS_access_extended
 			SYS_gettid
 			SYS_mkdir_extended
 			SYS_shared_region_check_np
```
