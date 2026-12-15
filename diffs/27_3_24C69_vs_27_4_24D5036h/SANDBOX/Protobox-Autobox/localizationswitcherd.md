## localizationswitcherd

> Group: ⬆️ Updated

```diff

 
 (deny iokit-open-service)
 (allow iokit-open-service
-	(iokit-registry-entry-class "AppleKeyStore")
+	(require-any
+		(iokit-registry-entry-class "AppleKeyStore")
+		(iokit-registry-entry-class "AppleVirtIONeuralEngineDevice")
+	)
 )
 
 (deny iokit-set-properties)

 		mach_exception_raise
 		mach_exception_raise_state
 		mach_exception_raise_state_identity
+		io_iterator_next
 		io_registry_entry_from_path
 		io_service_close
 		io_service_open_extended

 		task_get_special_port_from_user
 		task_set_special_port
 		semaphore_create
+		task_policy_set
 		task_set_exc_guard_behavior
 		vm_remap_external
 		vm_reallocate
```
