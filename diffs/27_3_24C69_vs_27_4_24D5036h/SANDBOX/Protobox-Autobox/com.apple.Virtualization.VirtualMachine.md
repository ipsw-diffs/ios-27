## com.apple.Virtualization.VirtualMachine

> Group: ⬆️ Updated

```diff

 		SYS_sendmsg
 		SYS_recvfrom
 		SYS_accept
+		SYS_getpeername
 		SYS_getsockname
 		SYS_access
 		SYS_kill

 		SYS_getxattr
 		SYS_fgetxattr
 		SYS_fsetxattr
+		SYS_fremovexattr
 		SYS_flistxattr
 		SYS_fsctl
 		SYS_posix_spawn

 		SYS_openat
 		SYS_renameat
 		SYS_faccessat
+		SYS_fchmodat
 		SYS_fstatat
 		SYS_fstatat64
+		SYS_linkat
 		SYS_unlinkat
+		SYS_symlinkat
 		SYS_mkdirat
 		SYS_bsdthread_ctl
 		SYS_openbyid_np

 		SYS_pwritev_nocancel
 		SYS_ulock_wait2
 		SYS_map_with_linking_np
-		SYS_freadlink)
+		SYS_freadlink
+		SYS_mkfifoat
+		SYS_mknodat)
 )
 
 (deny syscall-mach)

 		F_SETFD
 		F_GETFL
 		F_SETFL
+		F_PREALLOCATE
 		F_GETPATH
 		F_FULLFSYNC
 		F_GETPROTECTIONCLASS
```
