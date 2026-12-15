## deviceconfigurationd

> Group: ⬆️ Updated

```diff

 
 (deny mach-issue-extension)
 
-(deny mach-lookup)
+(deny mach-lookup
+	(require-all
+		(global-name "com.apple.dt.testmanagerd.uiprocess")
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
+		(require-not (system-attribute developer-mode))
+	)
+)
 
 (deny process-exec*)
 

 		task_set_special_port
 		semaphore_create
 		task_set_exc_guard_behavior
+		task_create_identity_token
 		vm_remap_external
 		vm_reallocate
 		mach_vm_copy
```
