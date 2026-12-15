## appleidsetupd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.userprofiles"))
 		(require-not (global-name "com.apple.SBUserNotification"))
 		(require-not (global-name "com.apple.mobile.usermanagerd.xpc"))
+		(require-not (global-name "com.apple.idsremoteurlconnectionagent.embedded.auth"))
 		(require-not (global-name "com.apple.storagekitd"))
 		(require-not (global-name "com.apple.coremedia.routediscoverer.xpc"))
 		(require-not (global-name "com.apple.inputservice.keyboardui"))

 		(require-not (global-name "com.apple.lsd.open"))
 		(require-not (global-name "com.apple.contactsd"))
 		(require-not (global-name "com.apple.CoreAuthentication.daemon"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.CompanionLink"))
 		(require-not (global-name "com.apple.CARenderServer"))
 		(require-not (system-attribute developer-mode))

 		thread_create_from_user
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		thread_terminate
 		thread_get_state_to_user
```
