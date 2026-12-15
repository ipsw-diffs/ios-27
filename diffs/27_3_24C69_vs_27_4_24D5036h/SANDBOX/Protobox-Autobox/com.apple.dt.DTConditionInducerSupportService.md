## com.apple.dt.DTConditionInducerSupportService

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.contactsd"))
 		(require-not (xpc-service-name "com.apple.MTLCompilerService"))
 		(require-not (xpc-service-name "com.apple.ImageIOXPCService"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )
```
