## ContinuityCaptureAgent

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.runningboard"))
 		(require-not (global-name "com.apple.coremedia.systemcontroller.xpc"))
 		(require-not (global-name "com.apple.dnssd.service"))
+		(require-not (global-name "com.apple.FileCoordination"))
 		(require-not (require-any
 			(global-name "com.apple.continuitycaptured")
 			(global-name "com.apple.mediacontinuitykit.coex")

 		(require-not (global-name "com.apple.coremedia.volumecontroller.xpc"))
 		(require-not (xpc-service-name "com.apple.audio.AudioConverterService.Hardened"))
 		(require-not (xpc-service-name "com.apple.MTLCompilerService"))
-		(require-not (global-name "com.apple.FileCoordination"))
 		(require-not (global-name "com.apple.CompanionLink"))
 		(require-not (global-name "com.apple.CARenderServer"))
 		(require-not (system-attribute developer-mode))

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		thread_policy_set
```
