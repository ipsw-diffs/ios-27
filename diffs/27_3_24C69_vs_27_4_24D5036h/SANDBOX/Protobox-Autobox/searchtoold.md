## searchtoold

> Group: ⬆️ Updated

```diff

 (allow iokit-open-service
 	(require-any
 		(iokit-registry-entry-class "AppleKeyStore")
+		(iokit-registry-entry-class "AppleM2ScalerCSCDriver")
 		(iokit-registry-entry-class "AppleVirtIONeuralEngineDevice")
 		(iokit-registry-entry-class "IOPMrootDomain")
 		(iokit-registry-entry-class "IOSurfaceRoot")

 		(require-not (global-name "com.apple.FileProvider"))
 		(require-not (global-name "com.apple.managedappdistributiond.xpc"))
 		(require-not (global-name "com.apple.mediaanalysisd.analysis"))
+		(require-not (global-name "com.apple.CoreAuthentication.daemon"))
 		(require-not (global-name "com.apple.callkit.callcontrollerhost"))
 		(require-not (global-name "com.apple.linkd.extension"))
 		(require-not (global-name "com.apple.appleneuralengine"))

 		(require-not (global-name "com.apple.idsremoteurlconnectionagent.embedded.auth"))
 		(require-not (global-name "com.apple.searchd"))
 		(require-not (global-name "com.apple.uservault"))
+		(require-not (global-name "com.apple.icloud.searchpartyd.beaconmanager.simplebeacon"))
 		(require-not (global-name "com.apple.suggestd.events"))
 		(require-not (global-name "com.apple.geod"))
 		(require-not (global-name "com.apple.commcenter.coretelephony.xpc"))
 		(require-not (global-name "com.apple.diagnosticd"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.carousel.notificationservice"))
 		(require-not (global-name "com.apple.usernotifications.listener"))
 		(require-not (global-name "com.apple.itunescloud.remote-request-execution-service"))

 		(require-not (global-name "com.apple.siri.orchestration.capabilities"))
 		(require-not (global-name "com.apple.biome.compute.source.user"))
 		(require-not (global-name "com.apple.distributed_notifications@1v3"))
+		(require-not (global-name "com.apple.CallHistorySyncHelper"))
 		(require-not (global-name "com.apple.SystemConfiguration.configd"))
 		(require-not (global-name "com.apple.modelmanager"))
 		(require-not (global-name "com.apple.symptom_analytics"))

 		(require-not (global-name "com.apple.contacts.poster.api"))
 		(require-not (global-name "com.apple.mediaremoted.xpc"))
 		(require-not (global-name "com.apple.containermanagerd"))
+		(require-not (global-name "com.apple.facetimemessagestored.service"))
 		(require-not (global-name "com.apple.runningboard"))
 		(require-not (global-name "com.apple.email.maild"))
 		(require-not (global-name "com.apple.fairplayd.xpc"))

 		(require-not (global-name "com.apple.locationd.registration"))
 		(require-not (global-name "com.apple.itunescloudd.xpc"))
 		(require-not (global-name "com.apple.FileCoordination"))
+		(require-not (global-name "com.apple.generativeexperiences.agentSessionStore"))
 		(require-not (global-name "com.apple.webprivacyd"))
 		(require-not (global-name "com.apple.mediaanalysisd.embeddingstore"))
 		(require-not (global-name "com.apple.searchd.background"))

 		(require-not (global-name "com.apple.proactive.PersonalizationPortrait.Contact"))
 		(require-not (global-name "com.apple.mediaanalysisd.service.public"))
 		(require-not (global-name "com.apple.linkd.application-service"))
+		(require-not (global-name "com.apple.passd.library"))
 		(require-not (global-name "com.apple.FSEvents"))
 		(require-not (global-name "com.apple.gpumemd.source"))
 		(require-not (global-name "com.apple.securityd"))

 		(require-not (global-name "com.apple.logd"))
 		(require-not (global-name "com.apple.analyticsd"))
 		(require-not (global-name "com.apple.identityservicesd.embedded.auth"))
+		(require-not (global-name "com.apple.routined.registration"))
 		(require-not (global-name "com.apple.containermanagerd.system"))
 		(require-not (global-name "com.apple.dmd.policy"))
 		(require-not (global-name "com.apple.mediaexperience.endpoint.xpc"))

 		(require-not (xpc-service-name "com.apple.StocksKitService"))
 		(require-not (xpc-service-name "com.apple.FileBrowsingServices.PathResolver"))
 		(require-not (xpc-service-name "com.apple.intents.intents-helper"))
-		(require-not (global-name "com.apple.CoreAuthentication.daemon"))
 		(require-not (global-name "com.apple.CARenderServer"))
 		(require-not (system-attribute developer-mode))
 	)

 		SYS_setsockopt
 		SYS_sigsuspend
 		SYS_gettimeofday
+		SYS_getrusage
 		SYS_readv
 		SYS_writev
 		SYS_fchown
```
