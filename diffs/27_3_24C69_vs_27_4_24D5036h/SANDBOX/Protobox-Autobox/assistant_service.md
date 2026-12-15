## assistant_service

> Group: ⬆️ Updated

```diff

 		(require-not (xpc-service-name "com.apple.audio.AudioConverterService"))
 		(require-not (xpc-service-name "com.apple.speech.localspeechrecognition"))
 		(require-not (xpc-service-name "com.apple.MTLCompilerService"))
+		(require-not (xpc-service-name "com.apple.CloudSharing.SPIHelper-iOS"))
 		(require-not (xpc-service-name "com.apple.ImageIOXPCService"))
 		(require-not (require-any
 			(xpc-service-name "com.apple.TVSearchServices.ActionService")

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		thread_terminate
```
