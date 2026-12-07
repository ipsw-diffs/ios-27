## app-extension-enhanced-security

> Group: ⬆️ Updated

```diff

 (deny file-clone)
 (allow file-clone
 	(require-all
+		(extension "com.apple.app-sandbox.read-write")
 		(require-any
-			(subpath "${FRONT_USER_HOME}")
-			(subpath "${HOME}")
+			(require-all
+				(require-any
+					(subpath "${FRONT_USER_HOME}")
+					(subpath "${HOME}")
+				)
+				(subpath "/private/var")
+				(regex #"^/private/var/(((mobile|euser[0-9]+)|[-0-9A-F]+)|Users/[^/]+)/Containers/(Temp/)?Data/[^/]+/[^/]+/")
+			)
+			(subpath "/private/var/PersonaVolumes/[^/]+/Containers/Data/[^/]+/[^/]+")
 		)
-		(subpath "/private/var")
-		(regex #"^/private/var/(((mobile|euser[0-9]+)|[-0-9A-F]+)|Users/[^/]+)/Containers/(Temp/)?Data/[^/]+/[^/]+/")
-		(extension "com.apple.app-sandbox.read-write")
-	)
-)
-(allow file-clone
-	(require-all
-		(subpath "/private/var/PersonaVolumes/[^/]+/Containers/Data/[^/]+/[^/]+")
-		(extension "com.apple.app-sandbox.read-write")
 	)
 )
 

 
 (allow file-write*
 	(require-all
+		(extension "com.apple.app-sandbox.read-write")
 		(require-any
-			(subpath "${FRONT_USER_HOME}")
-			(subpath "${HOME}")
+			(require-all
+				(require-any
+					(subpath "${FRONT_USER_HOME}")
+					(subpath "${HOME}")
+				)
+				(subpath "/private/var")
+				(regex #"^/private/var/(((mobile|euser[0-9]+)|[-0-9A-F]+)|Users/[^/]+)/Containers/(Temp/)?Data/[^/]+/[^/]+/")
+			)
+			(subpath "/private/var/PersonaVolumes/[^/]+/Containers/Data/[^/]+/[^/]+")
 		)
-		(subpath "/private/var")
-		(regex #"^/private/var/(((mobile|euser[0-9]+)|[-0-9A-F]+)|Users/[^/]+)/Containers/(Temp/)?Data/[^/]+/[^/]+/")
-		(extension "com.apple.app-sandbox.read-write")
-	)
-)
-(allow file-write*
-	(require-all
-		(subpath "/private/var/PersonaVolumes/[^/]+/Containers/Data/[^/]+/[^/]+")
-		(extension "com.apple.app-sandbox.read-write")
 	)
 )
 
 (allow file-write-data
 	(require-all
 		(require-any
-			(subpath "${FRONT_USER_HOME}")
-			(subpath "${HOME}")
+			(literal "/dev/null")
+			(literal "/dev/zero")
 		)
-		(subpath "/private/var")
-		(regex #"^/private/var/(((mobile|euser[0-9]+)|[-0-9A-F]+)|Users/[^/]+)/Containers/(Temp/)?Data/[^/]+/[^/]+/")
-		(extension "com.apple.app-sandbox.read-write")
+		(require-not (literal "/dev/dtracehelper"))
 	)
 )
 (allow file-write-data
 	(require-all
-		(subpath "/private/var/PersonaVolumes/[^/]+/Containers/Data/[^/]+/[^/]+")
 		(extension "com.apple.app-sandbox.read-write")
-	)
-)
-(allow file-write-data
-	(require-all
 		(require-any
-			(literal "/dev/null")
-			(literal "/dev/zero")
+			(require-all
+				(require-any
+					(subpath "${FRONT_USER_HOME}")
+					(subpath "${HOME}")
+				)
+				(subpath "/private/var")
+				(regex #"^/private/var/(((mobile|euser[0-9]+)|[-0-9A-F]+)|Users/[^/]+)/Containers/(Temp/)?Data/[^/]+/[^/]+/")
+			)
+			(subpath "/private/var/PersonaVolumes/[^/]+/Containers/Data/[^/]+/[^/]+")
 		)
-		(require-not (literal "/dev/dtracehelper"))
 	)
 )
 

 (allow mach-lookup
 	(global-name "com.apple.logd")
 )
-(allow mach-lookup
-	(require-all
-		(global-name "com.apple.analyticsd")
-		(require-not (global-name "com.apple.logd"))
-	)
-)
 (allow mach-lookup
 	(require-all
 		(global-name "com.apple.system.notification_center")
 		(require-not (global-name "com.apple.logd"))
-		(require-not (global-name "com.apple.analyticsd"))
 	)
 	(apply-message-filter
 		(allow mach-message-send

 	(require-all
 		(global-name "com.apple.mobilegestalt.xpc")
 		(require-not (global-name "com.apple.logd"))
-		(require-not (global-name "com.apple.analyticsd"))
 		(require-not (global-name "com.apple.system.notification_center"))
 		(require-not (xpc-service-name "*"))
 	)

 	(require-all
 		(global-name "com.apple.CARenderServer")
 		(require-not (global-name "com.apple.logd"))
-		(require-not (global-name "com.apple.analyticsd"))
 		(require-not (global-name "com.apple.system.notification_center"))
 		(require-not (xpc-service-name "*"))
 		(require-not (global-name "com.apple.mobilegestalt.xpc"))

 	(require-all
 		(global-name "com.apple.mobileassetd.v2")
 		(require-not (global-name "com.apple.logd"))
-		(require-not (global-name "com.apple.analyticsd"))
 		(require-not (global-name "com.apple.system.notification_center"))
 		(require-not (xpc-service-name "*"))
 		(require-not (global-name "com.apple.mobilegestalt.xpc"))

 	(require-all
 		(global-name "com.apple.coremedia.mediaparserd.utilities")
 		(require-not (global-name "com.apple.logd"))
-		(require-not (global-name "com.apple.analyticsd"))
 		(require-not (global-name "com.apple.system.notification_center"))
 		(require-not (xpc-service-name "*"))
 		(require-not (global-name "com.apple.mobilegestalt.xpc"))

 	(require-all
 		(global-name "com.apple.powerlog.plxpclogger.xpc")
 		(require-not (global-name "com.apple.logd"))
-		(require-not (global-name "com.apple.analyticsd"))
 		(require-not (global-name "com.apple.system.notification_center"))
 		(require-not (xpc-service-name "*"))
 		(require-not (global-name "com.apple.mobilegestalt.xpc"))

 	(require-all
 		(global-name "com.apple.audio.AudioComponentRegistrar")
 		(require-not (global-name "com.apple.logd"))
-		(require-not (global-name "com.apple.analyticsd"))
 		(require-not (global-name "com.apple.system.notification_center"))
 		(require-not (xpc-service-name "*"))
 		(require-not (global-name "com.apple.mobilegestalt.xpc"))

 	(require-all
 		(global-name "com.apple.system.logger")
 		(require-not (global-name "com.apple.logd"))
-		(require-not (global-name "com.apple.analyticsd"))
 		(require-not (global-name "com.apple.system.notification_center"))
 		(require-not (xpc-service-name "*"))
 		(require-not (global-name "com.apple.mobilegestalt.xpc"))

 		(require-not (global-name "com.apple.audio.AudioComponentRegistrar"))
 	)
 )
+(deny mach-lookup
+	(with no-report)
+	(require-all
+		(global-name "com.apple.analyticsd")
+		(require-not (global-name "com.apple.logd"))
+		(require-not (global-name "com.apple.system.notification_center"))
+		(require-not (xpc-service-name "*"))
+		(require-not (global-name "com.apple.mobilegestalt.xpc"))
+		(require-not (global-name "com.apple.CARenderServer"))
+		(require-not (global-name "com.apple.mobileassetd.v2"))
+		(require-not (global-name "com.apple.coremedia.mediaparserd.utilities"))
+		(require-not (global-name "com.apple.powerlog.plxpclogger.xpc"))
+		(require-not (global-name "com.apple.audio.AudioComponentRegistrar"))
+		(require-not (global-name "com.apple.system.logger"))
+	)
+)
 
 (allow mach-task-inspect
 	(target self)
```
