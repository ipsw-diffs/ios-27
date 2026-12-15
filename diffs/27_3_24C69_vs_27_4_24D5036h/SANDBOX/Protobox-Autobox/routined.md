## routined

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.proactive.PersonalizationPortrait.Connections"))
 		(require-not (global-name "com.apple.pearld"))
 		(require-not (global-name "com.apple.contactsd.support"))
+		(require-not (global-name "com.apple.Maps.MapsSync.shared"))
 		(require-not (global-name "com.apple.accessories.externalaccessory-server"))
 		(require-not (global-name "com.apple.imagent.embedded.auth"))
 		(require-not (global-name "com.apple.Maps.mapspushd"))

 		task_set_special_port
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_generate_corpse
 		task_map_corpse_info_64
 		task_set_exc_guard_behavior
```
