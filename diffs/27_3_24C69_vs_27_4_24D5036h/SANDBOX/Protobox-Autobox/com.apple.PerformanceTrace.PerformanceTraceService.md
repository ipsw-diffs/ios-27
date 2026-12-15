## com.apple.PerformanceTrace.PerformanceTraceService

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.swiftuitracingsupport.xpc"))
 		(require-not (xpc-service-name "com.apple.swiftuitracingsupport.xpc"))
 		(require-not (global-name "com.apple.FileCoordination"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.CARenderServer"))
 		(require-not (system-attribute developer-mode))
 	)

 
 (deny process-exec*)
 (allow process-exec*
-	(literal "/bin/sh")
+	(require-any
+		(literal "/bin/sh")
+		(literal "/usr/bin/plutil")
+	)
 )
 
 (deny socket-ioctl)
```
