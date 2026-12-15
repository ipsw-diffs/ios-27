## blastdoor-thumbnails

> Group: ⬆️ Updated

```diff

 	)
 )
 
-(allow file-read*
-	(require-all
-		(subpath "${HOME}/Library/UserNotifications")
-		(extension "com.apple.app-sandbox.read")
-	)
-)
 (allow file-read*
 	(require-all
 		(require-not (literal "/dev"))

 )
 (allow file-read*
 	(require-any
+		(extension "com.apple.app-sandbox.read")
 		(literal "/private/var/containers/Shared/SystemGroup/systemgroup.com.apple.mobilegestaltcache/Library/Caches/com.apple.MobileGestalt.plist")
 		(literal "/private/var/preferences/Logging/com.apple.diagnosticd.filter.plist")
 	)

 	(require-all
 		(require-not (literal "/private/var/run/syslog"))
 		(require-any
+			(extension "com.apple.app-sandbox.read")
 			(literal "/private/etc/localtime")
 			(literal "/private/var/containers/Shared/SystemGroup/systemgroup.com.apple.mobilegestaltcache/Library/Caches/com.apple.MobileGestalt.plist")
 			(literal "/private/var/preferences/Logging/com.apple.diagnosticd.filter.plist")

 					(subpath "/")
 				)
 			)
-			(require-all
-				(subpath "${HOME}/Library/UserNotifications")
-				(require-any
-					(extension "com.apple.app-sandbox.read")
-					(literal "/private/var/preferences/Logging/com.apple.diagnosticd.filter.plist")
-				)
-			)
 			(require-any
 				(literal "/etc")
 				(literal "/var")

 
 (deny mach-cross-domain-lookup)
 
+(allow mach-lookup
+	(global-name "com.apple.analyticsd")
+)
 (deny mach-lookup
 	(with no-report)
 	(require-all
```
