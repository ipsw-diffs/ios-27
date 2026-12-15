## agentstored

> Group: ⬆️ Updated

```diff

 		(iokit-registry-entry-class "${ENTITLEMENT:com.apple.security.iokit-user-client-class}")
 		(iokit-registry-entry-class "AppleKeyStoreUserClient")
 		(iokit-registry-entry-class "IOSurfaceAcceleratorClient")
+		(iokit-registry-entry-class "IOSurfaceAcceleratorParavirtClient")
 	)
 )
 

 	(require-any
 		(iokit-registry-entry-class "AppleKeyStore")
 		(iokit-registry-entry-class "AppleM2ScalerCSCDriver")
+		(iokit-registry-entry-class "AppleM2ScalerParavirtDriver")
 	)
 )
 

 		(require-not (global-name "com.apple.linkd.autoShortcut"))
 		(require-not (global-name "com.apple.fontservicesd"))
 		(require-not (global-name "com.apple.photos.service"))
-		(require-not (global-name "com.apple.FileCoordination"))
 		(require-not (global-name "com.apple.generativesearch.server.search"))
 		(require-not (global-name "com.apple.ProgressReporting"))
 		(require-not (xpc-service-name "com.apple.SetStoreUpdateService"))
 		(require-not (xpc-service-name "com.apple.intents.intents-helper"))
+		(require-not (global-name "com.apple.FileCoordination"))
 		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.CARenderServer"))
 		(require-not (system-attribute developer-mode))

 			SYS_select
 			SYS_fsync
 			SYS_sigsuspend
+			SYS_getrusage
 			SYS_readv
 			SYS_writev
 			SYS_rename

 		io_registry_create_iterator
 		io_registry_entry_from_path
 		io_registry_entry_get_name
+		io_service_close
 		io_service_open_extended
 		io_connect_method
 		io_server_version

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		thread_terminate
```
