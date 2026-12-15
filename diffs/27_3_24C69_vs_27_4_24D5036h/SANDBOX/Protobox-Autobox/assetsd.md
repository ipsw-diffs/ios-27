## assetsd

> Group: ⬆️ Updated

```diff

 (deny iokit-open-service)
 (allow iokit-open-service
 	(require-any
+		(iokit-registry-entry-class "AppleCamera")
 		(iokit-registry-entry-class "AppleH16CamIn")
 		(iokit-registry-entry-class "AppleJPEGDriver")
 		(iokit-registry-entry-class "AppleKeyStore")

 		(require-not (global-name "com.apple.appleneuralengine"))
 		(require-not (global-name "com.apple.duetactivityscheduler"))
 		(require-not (global-name "com.apple.healthd.server"))
+		(require-not (global-name "com.apple.mobileassetd.v2"))
 		(require-not (global-name "com.apple.lsd.mapdb"))
 		(require-not (global-name "com.apple.IIOBlastDoorService"))
 		(require-not (global-name "com.apple.translation.text"))

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		thread_terminate

 		APFSIOC_CLEAR_PURGEABLE
 		APFSIOC_GET_NEAR_LOW_DISK
 		APFSIOC_GET_PURGEABLE_FILE_FLAGS
+		APFSIOC_PURGEABLE_GET_FILE_INFO
 		FSIOC_CAS_BSDFLAGS
 		HFSIOC_GET_DESIRED_DISK)
 )
```
