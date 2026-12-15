## languageassetd

> Group: ⬆️ Updated

```diff

 		(require-not (xpc-service-name "com.apple.ImageIOXPCService"))
 		(require-not (xpc-service-name "com.apple.DictionaryServiceHelper"))
 		(require-not (global-name "com.apple.TextInput.rdt"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )
```
