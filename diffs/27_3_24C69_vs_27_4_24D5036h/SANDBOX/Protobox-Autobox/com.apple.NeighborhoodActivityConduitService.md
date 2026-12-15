## com.apple.NeighborhoodActivityConduitService

> Group: ⬆️ Updated

```diff

 (allow iokit-open-service
 	(require-any
 		(iokit-registry-entry-class "AGXAccelerator")
+		(iokit-registry-entry-class "AppleKeyStore")
 		(iokit-registry-entry-class "AppleParavirtGPU")
 		(iokit-registry-entry-class "IOSurfaceRoot")
 	)

 (allow ipc-posix-shm-read-data
 	(require-any
 		(ipc-posix-name "apple.cfprefs.daemonv1")
+		(ipc-posix-name "apple.cfprefs.system.daemonv1")
+		(ipc-posix-name "apple.cfprefs.user.daemonv1")
 		(ipc-posix-name "apple.shm.notification_center")
 	)
 )

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		thread_policy
```
