## CFNetworkAgent

> Group: ⬆️ Updated

```diff

 
 (deny ipc*)
 
+(deny ipc-posix-shm-read-data)
+(allow ipc-posix-shm-read-data
+	(require-any
+		(ipc-posix-name "apple.cfprefs.system.daemonv1")
+		(ipc-posix-name "apple.cfprefs.user.daemonv1")
+	)
+)
+
 (deny job-creation)
 
 (deny mach-issue-extension)

 	(require-all
 		(global-name "com.apple.dt.testmanagerd.uiprocess")
 		(require-not (global-name "com.apple.webinspector"))
+		(require-not (global-name "com.apple.system.notification_center"))
 		(require-not (global-name "com.apple.system.libinfo.muser"))
 		(require-not (global-name "com.apple.runningboard"))
 		(require-not (global-name "com.apple.nesessionmanager.content-filter"))

 		SYS_getumask
 		SYS_getattrlist
 		SYS_fsctl
+		SYS_posix_spawn
 		SYS_shm_open
 		SYS_sysctlbyname
 		SYS_stat_extended
```
