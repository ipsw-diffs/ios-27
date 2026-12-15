## backgroundassets.user

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.frontboard.systemappservices"))
 		(require-not (global-name "com.apple.mobile.keybagd.UserManager.xpc"))
 		(require-not (global-name "com.apple.iokit.powerdxpc"))
+		(require-not (global-name "com.apple.tccd"))
 		(require-not (global-name "com.apple.mobile.usermanagerd.xpc"))
 		(require-not (global-name "com.apple.commcenter.coretelephony.xpc"))
 		(require-not (global-name "com.apple.diagnosticd"))

 		(require-not (global-name "com.apple.appstored.xpc"))
 		(require-not (global-name "com.apple.cfnetwork.AuthBrokerAgent"))
 		(require-not (global-name "com.apple.timed.xpc"))
+		(require-not (global-name "com.apple.cloudd"))
 		(require-not (global-name "com.apple.nsurlsessiond"))
 		(require-not (global-name "com.apple.distributed_notifications@1v3"))
 		(require-not (global-name "com.apple.erm.logging"))
+		(require-not (require-any
+			(global-name "com.apple.backgroundassets.bapoc.absent")
+			(global-name "com.apple.dt.backgroundassets.developmentoverride")
+		))
 		(require-not (global-name "com.apple.nehelper"))
 		(require-not (global-name "com.apple.cfprefsd.daemon.system"))
 		(require-not (global-name "com.apple.containermanagerd"))
 		(require-not (global-name "com.apple.runningboard"))
 		(require-not (global-name "com.apple.cfnetwork.cfnetworkagent"))
 		(require-not (global-name "com.apple.dnssd.service"))
-		(require-not (global-name "com.apple.dt.backgroundassets.developmentoverride"))
 		(require-not (global-name "com.apple.usymptomsd"))
 		(require-not (global-name "com.apple.lsd.advertisingidentifiers"))
 		(require-not (global-name "com.apple.SystemConfiguration.NetworkInformation"))
 		(require-not (global-name "com.apple.diagd"))
+		(require-not (global-name "com.apple.xpc.activity.unmanaged"))
 		(require-not (global-name "com.apple.securityd"))
 		(require-not (global-name "com.apple.logd.events"))
 		(require-not (global-name "com.apple.nesessionmanager.content-filter"))

 			(xpc-service-name "com.apple.STExtractionService")
 			(xpc-service-name "com.apple.STExtractionService.privileged")
 		))
+		(require-not (xpc-service-name "com.apple.extensionkitservice"))
+		(require-not (xpc-service-name "com.apple.backgroundassets.managed.helper.service"))
 		(require-any
 			(require-all
 				(global-name "com.apple.dt.testmanagerd.uiprocess")

 			(require-all
 				(xpc-service-name "*")
 				(global-name "com.apple.dt.testmanagerd.uiprocess")
-				(require-not (xpc-service-name "com.apple.extensionkitservice"))
-				(require-not (xpc-service-name "com.apple.backgroundassets.managed.helper.service"))
 				(require-not (extension "com.apple.pluginkit.plugin-service"))
 				(require-not (global-name "com.apple.PowerManagement.control"))
 				(require-not (global-name "com.apple.FileCoordination"))

 		SYS_munmap
 		SYS_mprotect
 		SYS_madvise
+		SYS_dup2
 		SYS_fcntl
 		SYS_select
 		SYS_fsync

 		SYS_getxattr
 		SYS_fgetxattr
 		SYS_setxattr
+		SYS_fsetxattr
 		SYS_listxattr
 		SYS_flistxattr
 		SYS_fsctl
```
