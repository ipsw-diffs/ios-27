## agentmanagerd

> Group: ⬆️ Updated

```diff

 		(global-name "com.apple.dt.testmanagerd.uiprocess")
 		(require-not (global-name "com.apple.biome.access.user"))
 		(require-not (global-name "com.apple.powerlog.plxpclogger.xpc"))
+		(require-not (global-name "com.apple.iokit.powerdxpc"))
 		(require-not (global-name "com.apple.biome.PublicStreamAccessService"))
 		(require-not (global-name "com.apple.photos.service"))
 		(require-not (global-name "com.apple.privacyaccountingd"))

 		(require-not (global-name "com.apple.generativesearch.server.search"))
 		(require-not (global-name "com.apple.PowerManagement.control"))
 		(require-not (global-name "com.apple.FileCoordination"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )
```
