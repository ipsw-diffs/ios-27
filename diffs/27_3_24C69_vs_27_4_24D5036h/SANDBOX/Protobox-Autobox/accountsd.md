## accountsd

> Group: ⬆️ Updated

```diff

 (allow iokit-open-service
 	(require-any
 		(iokit-registry-entry-class "AppleKeyStore")
+		(iokit-registry-entry-class "AppleM2ScalerCSCDriver")
 		(iokit-registry-entry-class "AppleVirtIONeuralEngineDevice")
 		(iokit-registry-entry-class "IOPMrootDomain")
 	)

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		thread_terminate
```
