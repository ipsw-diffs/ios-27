## runningboardd

> Group: ⬆️ Updated

```diff

 
 (allow mach-derive-port)
 
+(allow mach-issue-extension
+	(require-all
+		(global-name "com.apple.logd")
+		(extension-class "com.apple.media-device-discovery.logging")
+	)
+)
+(allow mach-issue-extension
+	(require-all
+		(global-name "com.apple.logd.events")
+		(extension-class "com.apple.media-device-discovery.logging")
+	)
+)
+
 (allow mach-lookup
 	(require-all
 		(global-name "com.apple.system.notification_center")
```
