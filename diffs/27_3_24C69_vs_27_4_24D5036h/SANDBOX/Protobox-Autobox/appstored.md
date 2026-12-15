## appstored

> Group: ⬆️ Updated

```diff

 (deny iokit-open-service)
 (allow iokit-open-service
 	(require-any
+		(iokit-registry-entry-class "AppleKeyStore")
 		(iokit-registry-entry-class "AppleM2ScalerCSCDriver")
 		(iokit-registry-entry-class "AppleM2ScalerParavirtDriver")
 		(iokit-registry-entry-class "AppleParavirtGPU")

 	(require-any
 		(ipc-posix-name "appstored.run-once")
 		(ipc-posix-name "installcood.f.2fc67c96c6654d23")
+		(ipc-posix-name "purplebuddy.sentinel")
+	)
+)
+
+(deny ipc-posix-shm-read-data)
+(allow ipc-posix-shm-read-data
+	(require-any
+		(ipc-posix-name "apple.cfprefs.system.daemonv1")
+		(ipc-posix-name "apple.cfprefs.user.daemonv1")
 	)
 )
 

 		(require-not (global-name "com.apple.CoreAuthentication.daemon"))
 		(require-not (global-name "com.apple.itunescloud.music-subscription-status-service"))
 		(require-not (global-name "com.apple.symptom_diagnostics"))
+		(require-not (global-name "com.apple.duetactivityscheduler"))
 		(require-not (global-name "com.apple.ak.authorizationservices.xpc"))
 		(require-not (global-name "com.apple.accessibility.AXBackBoardServer"))
 		(require-not (global-name "com.apple.cdp.daemon"))

 		(require-not (global-name "com.apple.lsd.mapdb"))
 		(require-not (global-name "com.apple.IIOBlastDoorService"))
 		(require-not (global-name "com.apple.nanoprefsync"))
+		(require-not (global-name "com.apple.trustd"))
 		(require-not (global-name "com.apple.bird.token"))
+		(require-not (global-name "com.apple.system.notification_center"))
+		(require-not (global-name "com.apple.frontboard.systemappservices"))
 		(require-not (global-name "com.apple.attributionkitd.xpc.token-handoff"))
 		(require-not (require-any
 			(global-name "com.apple.ServicesPaymentAngel.presenter")

 		(require-not (global-name "com.apple.xpc.amsengagementd"))
 		(require-not (global-name "com.apple.coremedia.videocodecd.decompressionsession"))
 		(require-not (global-name "com.apple.apsd"))
+		(require-not (global-name "com.apple.accountsd.accountmanager"))
 		(require-not (global-name "com.apple.DiskArbitration.diskarbitrationd"))
 		(require-not (global-name "com.apple.powerlogHelperd.XPCService.xpc"))
 		(require-not (global-name "com.apple.coremedia.admin"))

 		(require-not (global-name "com.apple.spotlight.IndexAgent"))
 		(require-not (global-name "com.apple.biometrickitd"))
 		(require-not (global-name "com.apple.timed.xpc"))
+		(require-not (global-name "com.apple.nsurlsessiond"))
 		(require-not (global-name "com.apple.fairplayd.versioned"))
 		(require-not (global-name "com.apple.distributed_notifications@1v3"))
 		(require-not (global-name "com.apple.modelmanager"))

 		(require-not (global-name "com.apple.erm.logging"))
 		(require-not (global-name "com.apple.appmanagedfeatures.configuration"))
 		(require-not (global-name "com.apple.ctkd.token-client"))
-		(require-not (global-name "com.apple.AssetCacheLocatorService"))
 		(require-not (global-name "com.apple.managedconfiguration.profiled.public"))
 		(require-not (global-name "com.apple.lsd.appprotection"))
 		(require-not (global-name "com.apple.pluginkit.pkd"))

 		(require-not (global-name "com.apple.runningboard"))
 		(require-not (global-name "com.apple.AuthenticationServicesCore.AuthenticationServicesAgent"))
 		(require-not (global-name "com.apple.fairplayd.xpc"))
+		(require-not (global-name "com.apple.dnssd.service"))
 		(require-not (global-name "com.apple.appinstallationmetrics.xpc"))
 		(require-not (global-name "com.apple.replayd"))
 		(require-not (global-name "com.apple.cache_delete"))

 		(require-not (global-name "com.apple.pearld"))
 		(require-not (global-name "com.apple.corereporting.report-services"))
 		(require-not (global-name "com.apple.jetpackassetd.xpc"))
+		(require-not (global-name "com.apple.lsd.advertisingidentifiers"))
 		(require-not (global-name "com.apple.backupd"))
+		(require-not (global-name "com.apple.SystemConfiguration.DNSConfiguration"))
 		(require-not (global-name "com.apple.fairplayd"))
 		(require-not (global-name "com.apple.diagd"))
 		(require-not (global-name "com.apple.xpc.activity.unmanaged"))

 		(require-not (global-name "com.apple.ProgressReporting"))
 		(require-not (global-name "com.apple.logd"))
 		(require-not (global-name "com.apple.analyticsd"))
+		(require-not (global-name "com.apple.identityservicesd.embedded.auth"))
 		(require-not (global-name "com.apple.containermanagerd.system"))
 		(require-not (global-name "com.apple.spaceattributiond"))
 		(require-not (global-name "com.apple.lsd.open"))

 		(require-any
 			(require-all
 				(global-name "com.apple.dt.testmanagerd.uiprocess")
+				(require-not (global-name "com.apple.AssetCacheLocatorService"))
+				(require-not (global-name "com.apple.AppSSO.service-xpc"))
 				(require-not (global-name "com.apple.AppDistributionLaunchAngel"))
 				(require-not (system-attribute developer-mode))
 			)

 				(xpc-service-name "*")
 				(global-name "com.apple.dt.testmanagerd.uiprocess")
 				(require-not (extension "com.apple.pluginkit.plugin-service"))
+				(require-not (global-name "com.apple.AssetCacheLocatorService"))
+				(require-not (global-name "com.apple.AppSSO.service-xpc"))
 				(require-not (global-name "com.apple.AppDistributionLaunchAngel"))
 				(require-not (system-attribute developer-mode))
 			)

 		SYS_fchown
 		SYS_fchmod
 		SYS_rename
+		SYS_flock
 		SYS_sendto
 		SYS_shutdown
 		SYS_socketpair

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		thread_terminate

 		mach_vm_region_recurse
 		mach_vm_region
 		_mach_make_memory_entry
+		mach_vm_page_range_query
 		mach_vm_deferred_reclamation_buffer_flush
 		mach_vm_range_create
 		mach_vm_reallocate
```
