## USBCAccessoryUpdaterService

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.cfprefsd.daemon"))
 		(require-not (global-name "com.apple.logd"))
 		(require-not (global-name "com.apple.PowerManagement.control"))
+		(require-not (global-name "com.apple.FileCoordination"))
 		(require-not (system-attribute developer-mode))
 	)
 )

 		SYS_guarded_close_np
 		SYS_proc_rlimit_control
 		SYS_openat
+		SYS_renameat
 		SYS_fstatat
 		SYS_fstatat64
 		SYS_mkdirat

 			task_policy_set
 			vm_remap_external
 			vm_reallocate
+			mach_vm_copy
 			mach_vm_map_external
 			mach_vm_machine_attribute
 			_mach_make_memory_entry

 	(deny system-mac-syscall
 		(require-all
 			(require-not (mac-syscall-number 6))
+			(require-not (mac-syscall-number 4))
 			(require-not (mac-syscall-number 67))
 			(require-not (mac-syscall-number 2))
 		)
```
