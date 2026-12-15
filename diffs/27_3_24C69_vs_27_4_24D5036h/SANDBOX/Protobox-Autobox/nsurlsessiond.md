## nsurlsessiond

> Group: ⬆️ Updated

```diff

 		(require-not (require-any
 			(global-name "com.apple.Carousel.URLSessionPolicy")
 			(global-name "com.apple.activityprogress.avactivityprogressui.services")
-			(global-name "com.apple.coremedia.mediaplaybackd.assetdownloader.xpc")
 			(global-name "com.apple.nanotimekit.activecomplicationserver")
 		))
 		(require-not (global-name "com.apple.mobileassetd.v2"))

 			(xpc-service-name "com.apple.STExtractionService")
 			(xpc-service-name "com.apple.STExtractionService.privileged")
 		))
-		(require-not (xpc-service-name "com.apple.StreamingUnzipService"))
+		(require-not (global-name "com.apple.coremedia.mediaplaybackd.assetdownloader.xpc"))
+		(require-not (global-name "com.apple.coremedia.asset.xpc"))
 		(require-not (global-name "com.apple.commcenter.coretelephony.xpc"))
 		(require-not (global-name "com.apple.diagnosticd"))
 		(require-not (global-name "com.apple.CoreServices.coreservicesd"))

 		(require-not (global-name "com.apple.system.libinfo.muser"))
 		(require-not (global-name "com.apple.timed.xpc"))
 		(require-not (global-name "com.apple.distributed_notifications@1v3"))
-		(require-not (global-name "com.apple.spaceattributiond"))
+		(require-not (xpc-service-name "com.apple.StreamingUnzipService"))
 		(require-not (global-name "com.apple.cfprefsd.daemon.system"))
 		(require-not (global-name "com.apple.containermanagerd"))
 		(require-not (global-name "com.apple.runningboard"))

 		(require-not (global-name "com.apple.logd"))
 		(require-not (global-name "com.apple.analyticsd"))
 		(require-not (global-name "com.apple.containermanagerd.system"))
+		(require-not (global-name "com.apple.spaceattributiond"))
 		(require-not (system-attribute developer-mode))
 	)
 )
```
