## UARPAssetManagerServiceMobileAsset

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.cfprefsd.daemon.system"))
 		(require-not (global-name "com.apple.cfprefsd.daemon"))
 		(require-not (global-name "com.apple.FileCoordination"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )

 		SYS_fgetattrlist
 		SYS_fsetattrlist
 		SYS_fgetxattr
+		SYS_fsetxattr
 		SYS_fremovexattr
 		SYS_listxattr
 		SYS_flistxattr

 		MSC_mach_reply_port
 		MSC_task_self_trap
 		MSC_host_self_trap
+		MSC_semaphore_signal_trap
+		MSC_semaphore_timedwait_trap
 		MSC__kernelrpc_mach_port_guard_trap
 		MSC_mach_generate_activity_id
 		MSC_mach_msg2_trap

 		vm_remap_external
 		mach_make_memory_entry_64
 		vm_reallocate
+		mach_vm_copy
 		mach_vm_map_external
+		mach_vm_remap_external
 		mach_vm_region_recurse
 		_mach_make_memory_entry
 		mach_vm_range_create
```
