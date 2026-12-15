## AccessibilityUIServer

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.accessibility.MagnifierAngel.mach"))
 		(require-not (global-name "com.apple.audio.AudioUnitServer"))
 		(require-not (global-name "com.apple.TextInput.image-cache-server"))
+		(require-not (global-name "com.apple.ScreenTimeSettingsAgent.private"))
 		(require-not (global-name "com.apple.locationd.registration"))
 		(require-not (global-name "com.apple.telephonyutilities.callservicesdaemon.conversationmanager"))
 		(require-not (global-name "com.apple.iohideventsystem"))

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_dyld_process_info_notify_register
 		task_create_identity_token
```
