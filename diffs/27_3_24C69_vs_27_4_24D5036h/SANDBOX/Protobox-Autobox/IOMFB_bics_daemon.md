## IOMFB_bics_daemon

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.diagd"))
 		(require-not (global-name "com.apple.system.logger"))
 		(require-not (global-name "com.apple.logd"))
+		(require-not (global-name "com.apple.SBUserNotification"))
 		(require-not (global-name "com.apple.cfprefsd.daemon.system"))
 		(require-not (global-name "com.apple.cfprefsd.daemon"))
 		(require-not (global-name "com.apple.analyticsd"))
-		(require-not (global-name "com.apple.SBUserNotification"))
 		(require-not (global-name "com.apple.CARenderServer"))
 		(require-not (system-attribute developer-mode))
 	)

 		mach_make_memory_entry_64
 		vm_reallocate
 		mach_vm_map_external
+		mach_vm_remap_external
 		mach_vm_region_recurse
 		_mach_make_memory_entry
 		mach_vm_range_create
```
