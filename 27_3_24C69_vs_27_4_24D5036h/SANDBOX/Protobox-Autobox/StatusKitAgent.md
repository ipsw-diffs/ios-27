## StatusKitAgent

> Group: ⬆️ Updated

```diff

 		SYS_getxattr
 		SYS_setxattr
 		SYS_listxattr
+		SYS_flistxattr
 		SYS_fsctl
 		SYS_posix_spawn
 		SYS_shm_open

 		mach_vm_region_recurse
 		mach_vm_region
 		_mach_make_memory_entry
+		mach_vm_page_range_query
 		mach_vm_deferred_reclamation_buffer_flush
 		mach_vm_range_create
 		mach_vm_reallocate

 
 (deny system-fsctl)
 (allow system-fsctl
-	(fsctl-command FSIOC_CAS_BSDFLAGS)
+	(fsctl-command APFSIOC_GET_PURGEABLE_FILE_FLAGS FSIOC_CAS_BSDFLAGS)
 )
 
 (deny system-kas-info)
```
