## biometrickitd

> Group: ⬆️ Updated

```diff

 		(iokit-registry-entry-class "AppleSPUHIDDriverUserClient")
 		(iokit-registry-entry-class "IOHIDEventServiceFastPathUserClient")
 		(iokit-registry-entry-class "IOSurfaceRootUserClient")
+		(iokit-registry-entry-class "XCVMACMGrantUserClient")
 	)
 )
 

 		(iokit-registry-entry-class "AppleSPUHIDDriver")
 		(iokit-registry-entry-class "AppleSPUHIDEventDriver")
 		(iokit-registry-entry-class "IOSurfaceRoot")
+		(iokit-registry-entry-class "XCVMACMGrant")
 	)
 )
 

 	)
 )
 
-(deny process-exec*)
-(allow process-exec*
-	(require-any
-		(literal "/bin/sh")
-		(literal "/usr/bin/find")
-		(literal "/usr/bin/login")
+(deny process-exec*
+	(require-all
+		(require-not (literal "/usr/bin/login"))
+		(require-not (literal "/usr/bin/find"))
+		(require-not (literal "/bin/sh"))
+	)
+)
+(deny process-exec*
+	(require-all
+		(literal "/usr/local/bin/xcvmtouchid")
+		(require-not (system-attribute internal-build))
 	)
 )
 
```
