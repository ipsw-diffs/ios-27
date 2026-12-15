## BrowserEngineKit.Intermediary

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.family.ageRange.xpc"))
 		(require-not (global-name "com.apple.FileCoordination"))
 		(require-not (global-name "com.apple.DeviceConfigurationAgent.consumer"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )

 			vm_reallocate
 			mach_vm_copy
 			mach_vm_map_external
+			mach_vm_remap_external
 			mach_vm_region
 			_mach_make_memory_entry
 			mach_vm_range_create
```
