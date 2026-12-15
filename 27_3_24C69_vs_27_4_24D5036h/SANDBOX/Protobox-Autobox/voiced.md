## voiced

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.itunescloudd.xpc"))
 		(require-not (global-name "com.apple.coremedia.systemcontroller.xpc"))
 		(require-not (global-name "com.apple.dnssd.service"))
+		(require-not (global-name "com.apple.FileCoordination"))
 		(require-not (global-name "com.apple.xpc.activity.control"))
 		(require-not (global-name "com.apple.usymptomsd"))
 		(require-not (global-name "com.apple.SystemConfiguration.NetworkInformation"))

 		(require-not (global-name "com.apple.aggregated"))
 		(require-not (global-name "com.apple.coremedia.volumecontroller.xpc"))
 		(require-not (xpc-service-name "com.apple.MTLCompilerService"))
-		(require-not (global-name "com.apple.FileCoordination"))
 		(require-not (global-name "com.apple.AppSSO.service-xpc"))
 		(require-not (global-name "com.apple.ABDatabaseDoctor"))
 		(require-not (system-attribute developer-mode))
```
