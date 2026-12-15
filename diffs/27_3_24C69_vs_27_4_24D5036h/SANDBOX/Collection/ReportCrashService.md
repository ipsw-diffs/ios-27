## ReportCrashService

> Group: ⬆️ Updated

```diff

 )
 (deny file-map-executable)
 
+(allow file-read*
+	(require-all
+		(extension "com.apple.logd.read-only")
+		(require-any
+			(require-any
+				(subpath "/private/var/db/diagnostics")
+				(subpath "/private/var/db/uuidtext")
+			)
+			(require-any
+				(subpath "/private/var/db/timesync")
+				(subpath "/private/var/userdata/diagnostics")
+			)
+		)
+	)
+)
 (allow file-read*
 	(require-all
 		(require-not (literal "/dev"))

 	)
 )
 
+(allow file-read-data
+	(require-all
+		(extension "com.apple.logd.read-only")
+		(require-any
+			(require-any
+				(subpath "/private/var/db/diagnostics")
+				(subpath "/private/var/db/uuidtext")
+			)
+			(require-any
+				(subpath "/private/var/db/timesync")
+				(subpath "/private/var/userdata/diagnostics")
+			)
+		)
+	)
+)
 (allow file-read-data
 	(require-all
 		(require-not (literal "/dev"))

 
 (deny iokit-get-properties)
 (allow iokit-get-properties
-	(iokit-registry-entry-class "AppleSmartBattery")
+	(require-any
+		(iokit-registry-entry-class "AppleSmartBattery")
+		(iokit-registry-entry-class "IOUSBHostDevice")
+	)
 )
 
 (allow iokit-open-user-client

 		(iokit-registry-entry-class "AppleCredentialManagerUserClient")
 		(iokit-registry-entry-class "AppleKeyStoreUserClient")
 		(iokit-registry-entry-class "ApplePMGRUserClient")
+		(iokit-registry-entry-class "AppleSoCMiscUserClient")
 	)
 )
 

 	(require-any
 		(iokit-registry-entry-class "AppleCredentialManager")
 		(iokit-registry-entry-class "AppleKeyStore")
+		(iokit-registry-entry-class "AppleSoCMisc")
 		(iokit-registry-entry-class "AppleT[0-9]")
 		(iokit-registry-entry-class #"AppleT([0-9])+PMGR")
 	)

 	(require-all
 		(require-not (global-name "com.apple.distributed_notifications@1v3"))
 		(require-any
-			(global-name "com.apple.analyticsagent")
-			(global-name "com.apple.analyticsd")
 			(global-name "com.apple.mobilegestalt.xpc")
 			(require-all
 				(require-not (global-name "com.apple.tailspind"))
 				(require-any
 					(global-name "com.apple.OTATaskingAgent")
 					(global-name "com.apple.ReportMemoryException")
+					(global-name "com.apple.analyticsd")
 					(global-name "com.apple.biome.PublicStreamAccessService")
 					(global-name "com.apple.biome.access.system")
 					(global-name "com.apple.commcenter.coretelephony.xpc")

 					)
 				)
 			)
+			(require-any
+				(global-name "com.apple.analyticsagent")
+				(global-name "com.apple.metrickitsource.xpc")
+			)
 			(xpc-service-name "com.apple.ReportCrashService2")
 		)
 	)

 	(require-all
 		(require-not (global-name "com.apple.distributed_notifications@1v3"))
 		(require-any
-			(global-name "com.apple.analyticsagent")
-			(global-name "com.apple.analyticsd")
 			(global-name "com.apple.mobilegestalt.xpc")
 			(require-all
 				(require-not (global-name "com.apple.tailspind"))
 				(require-any
 					(global-name "com.apple.OTATaskingAgent")
 					(global-name "com.apple.ReportMemoryException")
+					(global-name "com.apple.analyticsd")
 					(global-name "com.apple.biome.PublicStreamAccessService")
 					(global-name "com.apple.biome.access.system")
 					(global-name "com.apple.commcenter.coretelephony.xpc")

 					)
 				)
 			)
+			(require-any
+				(global-name "com.apple.analyticsagent")
+				(global-name "com.apple.metrickitsource.xpc")
+			)
 			(xpc-service-name "com.apple.ReportCrashService2")
 		)
 	)

 	(require-all
 		(require-not (global-name "com.apple.distributed_notifications@1v3"))
 		(require-any
-			(global-name "com.apple.analyticsagent")
-			(global-name "com.apple.analyticsd")
 			(global-name "com.apple.mobilegestalt.xpc")
 			(require-all
 				(require-not (global-name "com.apple.tailspind"))
 				(require-any
 					(global-name "com.apple.OTATaskingAgent")
 					(global-name "com.apple.ReportMemoryException")
+					(global-name "com.apple.analyticsd")
 					(global-name "com.apple.biome.PublicStreamAccessService")
 					(global-name "com.apple.biome.access.system")
 					(global-name "com.apple.commcenter.coretelephony.xpc")

 					)
 				)
 			)
+			(require-any
+				(global-name "com.apple.analyticsagent")
+				(global-name "com.apple.metrickitsource.xpc")
+			)
 			(xpc-service-name "com.apple.ReportCrashService2")
 		)
 	)

 		SYS_kill
 		SYS_crossarch_trap
 		SYS_dup
+		SYS_pipe
 		SYS_getegid
 		SYS_sigaction
 		SYS_getgid
+		SYS_sigprocmask
+		SYS_sigaltstack
 		SYS_ioctl
+		SYS_readlink
 		SYS_umask
+		SYS_msync
 		SYS_munmap
 		SYS_mprotect
 		SYS_madvise
 		SYS_fcntl
 		SYS_sigsuspend
+		SYS_gettimeofday
 		SYS_writev
 		SYS_fchown
 		SYS_fchmod

 		SYS_setrlimit
 		SYS_mmap
 		SYS_lseek
+		SYS_ftruncate
 		SYS_sysctl
 		SYS_getumask
+		SYS_open_dprotected_np
+		SYS_openat_dprotected_np
 		SYS_getattrlist
 		SYS_getxattr
 		SYS_fgetxattr

 		SYS_shared_region_check_np
 		SYS_psynch_mutexwait
 		SYS_psynch_mutexdrop
+		SYS_psynch_cvbroad
 		SYS_psynch_cvsignal
 		SYS_psynch_cvwait
+		SYS_psynch_rw_rdlock
+		SYS_psynch_rw_wrlock
+		SYS_psynch_rw_unlock
+		SYS_psynch_cvclrprepost
 		SYS_iopolicysys
 		SYS_issetugid
 		SYS___pthread_kill

 		SYS_lstat64
 		SYS_getdirentries64
 		SYS_statfs64
+		SYS_fstatfs64
 		SYS_getfsstat64
 		SYS_bsdthread_create
 		SYS_bsdthread_terminate

 		SYS_pwrite_nocancel
 		SYS___semwait_signal_nocancel
 		SYS_fsgetpath
+		SYS_fileport_makeport
 		SYS_fileport_makefd
 		SYS_memorystatus_control
+		SYS_change_fdguard_np
+		SYS_getattrlistbulk
 		SYS_openat
 		SYS_openat_nocancel
+		SYS_faccessat
 		SYS_fchmodat
 		SYS_fchownat
 		SYS_fstatat
 		SYS_fstatat64
 		SYS_unlinkat
+		SYS_mkdirat
 		SYS_bsdthread_ctl
+		SYS_csrctl
 		SYS_stack_snapshot_with_config
 		SYS_persona
 		SYS_getentropy

 		SYS_ulock_wake
 		SYS_terminate_with_payload
 		SYS_abort_with_payload
+		SYS_os_fault_with_payload
 		SYS_pwritev
 		SYS_pwritev_nocancel
 		SYS_ulock_wait2

 (allow sysctl-read
 	(require-all
 		(require-not (sysctl-name "kern.bootargs"))
-		(require-not (sysctl-name "kern.bootsessionuuid"))
 		(require-not (sysctl-name "vm.footprint_suspend"))
 		(require-any
 			(require-any

 			(sysctl-name "hw.pagesize_compat")
 			(sysctl-name "hw.physicalcpu")
 			(sysctl-name "hw.target")
+			(sysctl-name "kern.bootsessionuuid")
+			(sysctl-name "kern.boottime")
 			(sysctl-name "kern.proc.pid.*")
 			(sysctl-name "kern.procargs2.*")
 			(sysctl-name "machdep.ptrauth_enabled")
```
