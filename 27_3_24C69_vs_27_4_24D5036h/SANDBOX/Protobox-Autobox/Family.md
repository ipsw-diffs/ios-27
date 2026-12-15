## Family

> Group: ⬆️ Updated

```diff

 		))
 		(require-not (global-name "com.apple.ak.anisette.xpc"))
 		(require-not (global-name "com.apple.coremedia.mediaplaybackd.formatreader.xpc"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.networkscored"))
 		(require-not (require-any
 			(global-name "com.apple.appprotectiond.extensioninfo")

 		SYS_socketpair
 		SYS_mkdir
 		SYS_rmdir
+		SYS_utimes
 		SYS_gethostuuid
 		SYS_pread
 		SYS_pwrite

 		SYS_guarded_write_np
 		SYS_guarded_pwrite_np
 		SYS_guarded_writev_np
+		SYS_renameatx_np
 		SYS_persona
 		SYS_work_interval_ctl
 		SYS_getentropy
```
