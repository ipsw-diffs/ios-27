## druid

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.iokit.powerdxpc"))
 		(require-not (global-name "com.apple.backboard.hid-services.xpc"))
 		(require-not (global-name "com.apple.hangtelemetryd"))
-		(require-not (xpc-service-name "com.apple.EventTimingProfileService"))
+		(require-not (xpc-service-name "com.apple.TextInputUI.SystemKeyboard"))
 		(require-not (global-name "com.apple.TextInput.preferences"))
 		(require-not (global-name "com.apple.coremedia.endpoint.xpc"))
 		(require-not (global-name "com.apple.SBUserNotification"))

 		(require-not (global-name "com.apple.backboard.hid.services"))
 		(require-not (global-name "com.apple.logd"))
 		(require-not (global-name "com.apple.analyticsd"))
-		(require-not (global-name "com.apple.swiftuitracingsupport.xpc"))
+		(require-not (xpc-service-name "com.apple.EventTimingProfileService"))
 		(require-not (global-name "com.apple.containermanagerd.system"))
 		(require-not (global-name "com.apple.mediaexperience.endpoint.xpc"))
 		(require-not (global-name "com.apple.airplay.endpoint.xpc"))
+		(require-not (global-name "com.apple.swiftuitracingsupport.xpc"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.CARenderServer"))
 		(require-not (system-attribute developer-mode))
 	)

 		host_info
 		host_get_io_master
 		host_get_clock_service
+		host_statistics_from_user
 		host_get_special_port
 		clock_get_time
 		mach_exception_raise
```
