## MessagesViewService

> Group: ⬆️ Updated

```diff

 			(global-name "com.apple.sharing.sharesheetrecipients")
 			(global-name "com.apple.stewied.xpc")
 		))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.networkscored"))
 		(require-not (global-name "com.apple.usernotifications.listener"))
 		(require-not (global-name "com.apple.itunescloud.remote-request-execution-service"))
```
