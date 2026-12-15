## SiriHeadlessService

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.coreduetd.knowledge"))
 		(require-not (global-name "com.apple.assistantd.odeon-remote"))
 		(require-not (global-name "com.apple.intelligentroutingd.xpc.media"))
-		(require-not (global-name "com.apple.siri.attendingstates.xpc"))
+		(require-not (require-any
+			(global-name "com.apple.assistant.device-context")
+			(global-name "com.apple.siri.attendingstates.xpc")
+		))
 		(require-not (global-name "com.apple.siri.audiopowerupdate.xpc"))
 		(require-not (global-name "com.apple.agentboardd.telemetry"))
 		(require-not (global-name "com.apple.wifi.manager"))
 		(require-not (global-name "com.apple.siri.orchestration.capabilities"))
 		(require-not (global-name "com.apple.audio.AudioSession"))
-		(require-not (global-name "com.apple.assistant.device-context"))
+		(require-not (global-name "com.apple.intelligenceflow.activation.prewarm"))
 		(require-not (global-name "com.apple.campo"))
 		(require-not (global-name "com.apple.mobileasset.autoasset"))
 		(require-not (global-name "com.apple.itunescloudd.xpc"))

 		(require-not (global-name "com.apple.homed.xpc"))
 		(require-not (global-name "com.apple.siri.uaf.service"))
 		(require-not (global-name "com.apple.siri.uaf.subscription.service"))
-		(require-not (global-name "com.apple.intelligenceflow.activation.prewarm"))
 		(require-not (global-name "com.apple.SiriVOXService.client"))
 		(require-not (system-attribute developer-mode))
 	)

 (deny process-exec*)
 
 (deny socket-ioctl)
+(allow socket-ioctl
+	(ioctl-command
+		SIOCGIFCONSTRAINED
+		SIOCGIFDELEGATE
+		SIOCGIFEXPENSIVE
+		SIOCGIFFLAGS
+		SIOCGIFFUNCTIONALTYPE
+		SIOCGIFLINKQUALITYMETRIC
+		SIOCGIFMTU
+		SIOCGIFULTRACONSTRAINED)
+)
 
 (deny syscall-unix)
 (allow syscall-unix
```
