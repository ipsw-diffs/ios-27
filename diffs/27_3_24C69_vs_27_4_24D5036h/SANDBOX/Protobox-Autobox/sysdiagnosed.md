## sysdiagnosed

> Group: ⬆️ Updated

```diff

 				(require-not (literal "/System/Library/Frameworks/SystemConfiguration.framework/get-network-info"))
 				(require-not (literal "/bin/bash"))
 				(require-not (literal "/usr/sbin/kextstat"))
-				(require-not (require-any
-					(literal "/bin/df")
-					(literal "/bin/ps")
-					(literal "/usr/libexec/remotectl")
-				))
 				(require-not (require-any
 					(literal "/usr/sbin/lsof")
 					(literal "/usr/sbin/spindump")
 				))
 				(require-not (literal "/bin/launchctl"))
+				(require-not (require-any
+					(literal "/bin/df")
+					(literal "/bin/ps")
+					(literal "/usr/libexec/remotectl")
+				))
 				(require-not (literal "/usr/bin/plutil"))
 				(require-not (require-any
 					(literal "/usr/bin/sw_vers")

 				(require-not (literal "/System/Library/Frameworks/SystemConfiguration.framework/get-network-info"))
 				(require-not (literal "/bin/bash"))
 				(require-not (literal "/usr/sbin/kextstat"))
-				(require-not (require-any
-					(literal "/bin/df")
-					(literal "/bin/ps")
-					(literal "/usr/libexec/remotectl")
-				))
 				(require-not (require-any
 					(literal "/usr/sbin/lsof")
 					(literal "/usr/sbin/spindump")
 				))
 				(require-not (literal "/bin/launchctl"))
+				(require-not (require-any
+					(literal "/bin/df")
+					(literal "/bin/ps")
+					(literal "/usr/libexec/remotectl")
+				))
 				(require-not (literal "/usr/bin/plutil"))
 				(require-not (require-any
 					(literal "/usr/bin/sw_vers")

 				(require-not (literal "/System/Library/Frameworks/SystemConfiguration.framework/get-network-info"))
 				(require-not (literal "/bin/bash"))
 				(require-not (literal "/usr/sbin/kextstat"))
-				(require-not (require-any
-					(literal "/bin/df")
-					(literal "/bin/ps")
-					(literal "/usr/libexec/remotectl")
-				))
 				(require-not (require-any
 					(literal "/usr/sbin/lsof")
 					(literal "/usr/sbin/spindump")
 				))
 				(require-not (literal "/bin/launchctl"))
+				(require-not (require-any
+					(literal "/bin/df")
+					(literal "/bin/ps")
+					(literal "/usr/libexec/remotectl")
+				))
 				(require-not (literal "/usr/bin/plutil"))
 				(require-not (require-any
 					(literal "/usr/bin/sw_vers")

 				(require-not (literal "/System/Library/Frameworks/SystemConfiguration.framework/get-network-info"))
 				(require-not (literal "/bin/bash"))
 				(require-not (literal "/usr/sbin/kextstat"))
-				(require-not (require-any
-					(literal "/bin/df")
-					(literal "/bin/ps")
-					(literal "/usr/libexec/remotectl")
-				))
 				(require-not (require-any
 					(literal "/usr/sbin/lsof")
 					(literal "/usr/sbin/spindump")
 				))
 				(require-not (literal "/bin/launchctl"))
+				(require-not (require-any
+					(literal "/bin/df")
+					(literal "/bin/ps")
+					(literal "/usr/libexec/remotectl")
+				))
 				(require-not (literal "/usr/bin/plutil"))
 				(require-not (require-any
 					(literal "/usr/bin/sw_vers")
```
