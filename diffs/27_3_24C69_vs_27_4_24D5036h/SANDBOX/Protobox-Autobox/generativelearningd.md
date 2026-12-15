## generativelearningd

> Group: ⬆️ Updated

```diff

 (deny mach-lookup
 	(require-all
 		(global-name "com.apple.dt.testmanagerd.uiprocess")
+		(require-not (global-name "com.apple.biome.access.user"))
 		(require-not (global-name "com.apple.linkd.registry"))
 		(require-not (global-name "com.apple.managedappdistributiond.xpc"))
 		(require-not (global-name "com.apple.mediaanalysisd.analysis"))

 		(require-not (global-name "com.apple.frontboard.systemappservices"))
 		(require-not (global-name "com.apple.mobilemail.services.xpc"))
 		(require-not (global-name "com.apple.powerlog.plxpclogger.xpc"))
+		(require-not (global-name "com.apple.biome.PublicStreamAccessService"))
 		(require-not (global-name "com.apple.assistant.cdm"))
 		(require-not (global-name "com.apple.searchd"))
 		(require-not (global-name "com.apple.suggestd.events"))
```
