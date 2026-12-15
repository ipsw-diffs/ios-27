## communicationtrustd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.nehelper"))
 		(require-not (global-name "com.apple.privacyaccountingd"))
 		(require-not (global-name "com.apple.contacts.poster.api"))
+		(require-not (global-name "com.apple.cfnetwork.cfnetworkagent"))
 		(require-not (global-name "com.apple.dnssd.service"))
 		(require-not (global-name "com.apple.usymptomsd"))
 		(require-not (global-name "com.apple.StatusKit.publish"))

 		semaphore_destroy
 		task_set_exc_guard_behavior
 		task_create_identity_token
+		thread_policy
 		vm_remap_external
 		mach_make_memory_entry_64
 		vm_reallocate

 		F_RDADVISE
 		F_NOCACHE
 		F_GETPATH
+		F_FULLFSYNC
 		F_GETPROTECTIONCLASS
 		F_SETPROTECTIONCLASS
 		F_BARRIERFSYNC
```
