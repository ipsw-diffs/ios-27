## managedappdistributiond

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.erm.logging"))
 		(require-not (global-name "com.apple.manageddeviced"))
 		(require-not (global-name "com.apple.ctkd.token-client"))
-		(require-not (global-name "com.apple.AssetCacheLocatorService"))
 		(require-not (global-name "com.apple.managedconfiguration.profiled.public"))
 		(require-not (global-name "com.apple.fontservicesd"))
 		(require-not (global-name "com.apple.nehelper"))

 		(require-any
 			(require-all
 				(global-name "com.apple.dt.testmanagerd.uiprocess")
+				(require-not (global-name "com.apple.AssetCacheLocatorService"))
 				(require-not (global-name "com.apple.AppSSO.service-xpc"))
 				(require-not (global-name "com.apple.AppDistributionLaunchAngel"))
 				(require-not (system-attribute developer-mode))

 				(xpc-service-name "*")
 				(global-name "com.apple.dt.testmanagerd.uiprocess")
 				(require-not (extension "com.apple.pluginkit.plugin-service"))
+				(require-not (global-name "com.apple.AssetCacheLocatorService"))
 				(require-not (global-name "com.apple.AppSSO.service-xpc"))
 				(require-not (global-name "com.apple.AppDistributionLaunchAngel"))
 				(require-not (system-attribute developer-mode))

 		thread_create_from_user
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		thread_terminate
```
