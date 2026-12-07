## container

> Group: ⬆️ Updated

```diff

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.AOSNotification")
-		(%entitlement-is-bool-true "com.apple.aosnotification.aosnotifyd-access")
+		(global-name "com.apple.telephonyutilities.callservicesdaemon.ptt")
+		(%entitlement-is-bool-true "com.apple.developer.push-to-talk")
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.MusicKit.UI")
-		(require-any
-			(%entitlement-is-bool-true "com.apple.storekit.cloud-service-exempted-from-tcc-access")
-			(extension "com.apple.tcc.kTCCServiceMediaLibrary")
-		)
+		(global-name "com.apple.mobile.usermanagerd.xpc")
+		(process-attribute is-apple-signed-executable)
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(process-attribute is-apple-signed-executable)
-		(require-any
-			(global-name "com.apple.ReportCrash")
-			(global-name "com.apple.osanalytics.osanalyticshelper")
-			(require-any
-				(global-name "com.apple.ReportCrash.DirectoryService")
-				(global-name "com.apple.ReportCrash.SafetyNet")
-				(global-name "com.apple.ReportCrash.StackShot")
-			)
-		)
+		(global-name "com.apple.browserkitd")
+		(%entitlement-is-present "com.apple.developer.web-browser")
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.identityservicesd.embedded.auth")
+		(global-name "com.apple.idsremoteurlconnectionagent.embedded.auth")
 		(require-any
-			(require-any
-				(signing-identifier "com.apple.WorkflowKit.ShortcutsIntents")
-				(signing-identifier "com.apple.shortcuts.watch")
-			)
-			(signing-identifier "com.apple.WorkflowKit.BackgroundShortcutRunner")
-			(signing-identifier "com.apple.shortcuts")
+			(%entitlement-is-bool-true "com.apple.private.ids.remoteurlconnection")
+			(%entitlement-is-bool-true "com.apple.private.imcore.imremoteurlconnection")
 		)
 	)
 )
 (allow mach-lookup
 	(require-all
-		(signing-identifier "com.apple.Maps")
+		(global-name "com.apple.siri.vocabularyupdates")
 		(require-any
-			(global-name "com.apple.PowerManagement.control")
-			(global-name "com.apple.assistant.analytics")
-			(global-name "com.apple.iokit.powerdxpc")
-			(global-name "com.apple.nanomaps.xpc.GeoServices.Navigation")
-			(global-name "com.apple.nanomaps.xpc.Navigation")
-			(global-name "com.apple.powerlog.plxpclogger.xpc")
+			(%entitlement-is-bool-true "com.apple.developer.siri")
+			(%entitlement-is-bool-true "com.apple.siri.synapse")
 		)
 	)
 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.sirievaluationd")
+		(global-name "com.apple.MusicKit.UI")
 		(require-any
-			(%entitlement-is-bool-true "com.apple.private.amfi.can-execute-cdhash")
-			(system-attribute developer-mode)
+			(%entitlement-is-bool-true "com.apple.storekit.cloud-service-exempted-from-tcc-access")
+			(extension "com.apple.tcc.kTCCServiceMediaLibrary")
 		)
 	)
 )

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.cache_delete")
+		(global-name "com.apple.PowerManagement.control")
 		(require-any
-			(%entitlement-is-bool-true "com.apple.mobile.deleted.AllowFreeSpace")
-			(%entitlement-is-present "com.apple.private.CacheDelete")
+			(signing-identifier "com.apple.WorkflowKit.ShortcutsIntents")
+			(signing-identifier "com.apple.shortcuts.watch")
 		)
 	)
 )
 (allow mach-lookup
 	(require-all
+		(global-name "com.apple.messages.critical-messaging")
 		(require-any
-			(global-name "com.apple.AuthenticationServices.AuthenticationServicesAgent.VerificationCodes")
-			(global-name "com.apple.AuthenticationServicesCore.AuthenticationServicesAgent.CredentialExchange")
+			(%entitlement-is-present "com.apple.developer.messages.critical-messaging")
+			(%entitlement-is-present "com.apple.developer.upi-device-validation")
 		)
-		(%entitlement-is-present "com.apple.developer.authentication-services.autofill-credential-provider")
 	)
 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.nanoprefsync")
-		(signing-identifier "com.apple.iBooks")
+		(global-name "com.apple.sirievaluationd")
+		(require-any
+			(%entitlement-is-bool-true "com.apple.private.amfi.can-execute-cdhash")
+			(system-attribute developer-mode)
+		)
 	)
 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.VideoSubscriberAccount.videosubscriptionsd")
-		(require-any
-			(%entitlement-is-bool-true "com.apple.developer.video-subscription-registration")
-			(%entitlement-is-bool-true "com.apple.private.subscriptionservice.all-sources.read-only")
-			(%entitlement-is-bool-true "com.apple.private.subscriptionservice.internal")
-			(%entitlement-is-bool-true "com.apple.private.subscriptionservice.web-sources.read-write")
-			(%entitlement-is-bool-true "com.apple.smoot.subscriptionservice")
-		)
+		(global-name "com.apple.managedconfiguration.profiled")
+		(%entitlement-is-bool-true "com.apple.managedconfiguration.profiled-access")
 	)
 )
 (allow mach-lookup
 	(require-all
-		(xpc-service-name "com.apple.StreamingUnzipService")
-		(require-any
-			(signing-identifier "com.apple.Home")
-			(signing-identifier "com.apple.Home.HomeControlService")
-		)
+		(global-name "com.apple.seserviced.credential.manager")
+		(%entitlement-is-present "com.apple.developer.secure-element-credential")
 	)
 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.messages.critical-messaging")
-		(require-any
-			(%entitlement-is-present "com.apple.developer.messages.critical-messaging")
-			(%entitlement-is-present "com.apple.developer.upi-device-validation")
-		)
+		(global-name "com.apple.StreamReceiverDisplay.sessions")
+		(%entitlement-is-bool-true "com.apple.developer.foveated-streaming-session")
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.nanoprefsync")
-		(signing-identifier "com.apple.Music")
+		(signing-identifier "com.apple.Bridge")
+		(require-any
+			(global-name "com.apple.PowerManagement.control")
+			(global-name "com.apple.iokit.powerdxpc")
+			(global-name "com.apple.powerlog.plxpclogger.xpc")
+		)
 	)
 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.coreduetd")
-		(process-attribute is-apple-signed-executable)
+		(global-name "com.apple.icloud.findmydeviced")
+		(require-any
+			(%entitlement-is-bool-true "com.apple.aosnotification.aosnotifyd-access")
+			(%entitlement-is-bool-true "com.apple.icloud.findmydeviced.access")
+		)
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.bulletinboard.observerconnection")
-		(%entitlement-is-bool-true "com.apple.bulletinboard.observer")
+		(global-name "com.apple.FileCoordination")
+		(signing-identifier "com.apple.Music")
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.siri.vocabularyupdates")
+		(global-name "com.apple.VideoSubscriberAccount.videosubscriptionsd")
 		(require-any
-			(%entitlement-is-bool-true "com.apple.developer.siri")
-			(%entitlement-is-bool-true "com.apple.siri.synapse")
+			(%entitlement-is-bool-true "com.apple.developer.video-subscription-registration")
+			(%entitlement-is-bool-true "com.apple.private.subscriptionservice.all-sources.read-only")
+			(%entitlement-is-bool-true "com.apple.private.subscriptionservice.internal")
+			(%entitlement-is-bool-true "com.apple.private.subscriptionservice.web-sources.read-write")
+			(%entitlement-is-bool-true "com.apple.smoot.subscriptionservice")
 		)
 	)
 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.FileCoordination")
-		(signing-identifier "com.apple.Music")
+		(global-name "com.apple.icfcallserver")
+		(%entitlement-is-bool-true "com.apple.private.icfcallserver")
 	)
 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.safarifetcherd")
-		(signing-identifier "com.apple.mobilesafari")
+		(global-name "com.apple.powerlog.plxpclogger.xpc")
+		(require-any
+			(signing-identifier "com.apple.WorkflowKit.ShortcutsIntents")
+			(signing-identifier "com.apple.shortcuts.watch")
+		)
 	)
 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.managedconfiguration.profiled")
-		(%entitlement-is-bool-true "com.apple.managedconfiguration.profiled-access")
+		(global-name "com.apple.iokit.powerdxpc")
+		(require-any
+			(signing-identifier "com.apple.WorkflowKit.ShortcutsIntents")
+			(signing-identifier "com.apple.shortcuts.watch")
+		)
 	)
 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.icfcallserver")
-		(%entitlement-is-bool-true "com.apple.private.icfcallserver")
+		(global-name "com.apple.cache_delete")
+		(require-any
+			(%entitlement-is-bool-true "com.apple.mobile.deleted.AllowFreeSpace")
+			(%entitlement-is-present "com.apple.private.CacheDelete")
+		)
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.PowerManagement.control")
-		(require-any
-			(signing-identifier "com.apple.WorkflowKit.ShortcutsIntents")
-			(signing-identifier "com.apple.shortcuts.watch")
-		)
+		(global-name "com.apple.sigmond")
+		(process-attribute is-apple-signed-executable)
 	)
 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.iokit.powerdxpc")
-		(require-any
-			(signing-identifier "com.apple.WorkflowKit.ShortcutsIntents")
-			(signing-identifier "com.apple.shortcuts.watch")
-		)
+		(global-name "com.apple.replayd")
+		(process-attribute is-plugin)
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.sigmond")
 		(process-attribute is-apple-signed-executable)
+		(require-any
+			(global-name "com.apple.ReportCrash")
+			(global-name "com.apple.osanalytics.osanalyticshelper")
+			(require-any
+				(global-name "com.apple.ReportCrash.DirectoryService")
+				(global-name "com.apple.ReportCrash.SafetyNet")
+				(global-name "com.apple.ReportCrash.StackShot")
+			)
+		)
 	)
 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.StreamReceiverDisplay.sessions")
-		(%entitlement-is-bool-true "com.apple.developer.foveated-streaming-session")
+		(global-name "com.apple.mobile.keybagd.xpc")
+		(require-any
+			(%entitlement-is-bool-true "com.apple.private.amfi.can-execute-cdhash")
+			(signing-identifier "com.apple.WebContentFilter.remoteUI.WebContentAnalysisUI")
+		)
 	)
 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.lsd.xpc")
-		(signing-identifier "com.apple.mobilesafari")
+		(global-name "com.apple.AOSNotification")
+		(%entitlement-is-bool-true "com.apple.aosnotification.aosnotifyd-access")
 	)
 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.coreidvd.digital-presentment.xpc")
-		(%entitlement-is-present "com.apple.developer.in-app-identity-presentment")
-		(%entitlement-is-present "com.apple.developer.in-app-identity-presentment.merchant-identifiers")
+		(global-name "com.apple.lsd.xpc")
+		(signing-identifier "com.apple.mobilesafari")
 	)
 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.replayd")
-		(process-attribute is-plugin)
+		(xpc-service-name "com.apple.StreamingUnzipService")
+		(require-any
+			(signing-identifier "com.apple.Home")
+			(signing-identifier "com.apple.Home.HomeControlService")
+		)
 	)
 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.mobile.usermanagerd.xpc")
-		(process-attribute is-apple-signed-executable)
+		(signing-identifier "com.apple.mobilemail")
+		(require-any
+			(global-name "com.apple.backupd")
+			(global-name "com.apple.bulletindistributord.server")
+			(global-name "com.apple.harvestd.manager")
+			(global-name "com.apple.identityservicesd.embedded.auth")
+			(global-name "com.apple.mobilemail")
+			(global-name "com.apple.nanoprefsync")
+			(global-name "com.apple.routined.registration")
+			(global-name "com.apple.sharingd.nsxpc")
+		)
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.idsremoteurlconnectionagent.embedded.auth")
+		(process-attribute is-apple-signed-executable)
 		(require-any
-			(%entitlement-is-bool-true "com.apple.private.ids.remoteurlconnection")
-			(%entitlement-is-bool-true "com.apple.private.imcore.imremoteurlconnection")
+			(global-name "com.apple.SharedWebCredentials")
+			(global-name "com.apple.dataaccess.dataaccessd")
+			(global-name "com.apple.exchangesyncd")
+			(xpc-service-name "com.apple.LORemoteUIPinService")
+			(xpc-service-name "com.apple.ctcategories.service")
 		)
 	)
 )

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.telephonyutilities.callservicesdaemon.ptt")
-		(%entitlement-is-bool-true "com.apple.developer.push-to-talk")
+		(global-name "com.apple.nanoprefsync")
+		(signing-identifier "com.apple.Music")
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.seserviced.credential.manager")
-		(%entitlement-is-present "com.apple.developer.secure-element-credential")
+		(global-name "com.apple.safarifetcherd")
+		(signing-identifier "com.apple.mobilesafari")
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(process-attribute is-apple-signed-executable)
 		(require-any
-			(global-name "com.apple.SharedWebCredentials")
-			(global-name "com.apple.dataaccess.dataaccessd")
-			(global-name "com.apple.exchangesyncd")
-			(xpc-service-name "com.apple.LORemoteUIPinService")
-			(xpc-service-name "com.apple.ctcategories.service")
+			(global-name "com.apple.ServicesPaymentAngel")
+			(global-name "com.apple.ServicesPaymentAngel.jetpackAssets")
 		)
+		(%entitlement-is-present "com.apple.private.applemediaservices")
 	)
 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.mobile.keybagd.xpc")
-		(require-any
-			(%entitlement-is-bool-true "com.apple.private.amfi.can-execute-cdhash")
-			(signing-identifier "com.apple.WebContentFilter.remoteUI.WebContentAnalysisUI")
-		)
+		(global-name "com.apple.ThreadNetwork.xpc")
+		(%entitlement-is-bool-true "com.apple.developer.networking.manage-thread-network-credentials")
+	)
+)
+(allow mach-lookup
+	(require-all
+		(global-name "com.apple.coreidvd.digital-presentment.xpc")
+		(%entitlement-is-present "com.apple.developer.in-app-identity-presentment")
+		(%entitlement-is-present "com.apple.developer.in-app-identity-presentment.merchant-identifiers")
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.powerlog.plxpclogger.xpc")
-		(require-any
-			(signing-identifier "com.apple.WorkflowKit.ShortcutsIntents")
-			(signing-identifier "com.apple.shortcuts.watch")
-		)
+		(global-name "com.apple.nanoprefsync")
+		(signing-identifier "com.apple.iBooks")
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.coreidvd.mobile-document-provider-registration.xpc")
-		(%entitlement-is-present "com.apple.developer.identity-document-services.document-provider.mobile-document-types")
+		(require-any
+			(global-name "com.apple.AuthenticationServices.AuthenticationServicesAgent.VerificationCodes")
+			(global-name "com.apple.AuthenticationServicesCore.AuthenticationServicesAgent.CredentialExchange")
+		)
+		(%entitlement-is-present "com.apple.developer.authentication-services.autofill-credential-provider")
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.browserkitd")
-		(%entitlement-is-present "com.apple.developer.web-browser")
+		(global-name "com.apple.identityservicesd.embedded.auth")
+		(require-any
+			(require-any
+				(signing-identifier "com.apple.WorkflowKit.ShortcutsIntents")
+				(signing-identifier "com.apple.shortcuts.watch")
+			)
+			(signing-identifier "com.apple.WorkflowKit.BackgroundShortcutRunner")
+			(signing-identifier "com.apple.shortcuts")
+		)
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(signing-identifier "com.apple.Bridge")
-		(require-any
-			(global-name "com.apple.PowerManagement.control")
-			(global-name "com.apple.iokit.powerdxpc")
-			(global-name "com.apple.powerlog.plxpclogger.xpc")
-		)
+		(global-name "com.apple.bulletinboard.observerconnection")
+		(%entitlement-is-bool-true "com.apple.bulletinboard.observer")
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(signing-identifier "com.apple.mobilemail")
-		(require-any
-			(global-name "com.apple.backupd")
-			(global-name "com.apple.bulletindistributord.server")
-			(global-name "com.apple.harvestd.manager")
-			(global-name "com.apple.identityservicesd.embedded.auth")
-			(global-name "com.apple.mobilemail")
-			(global-name "com.apple.nanoprefsync")
-			(global-name "com.apple.routined.registration")
-			(global-name "com.apple.sharingd.nsxpc")
-		)
+		(global-name "com.apple.coreidvd.mobile-document-provider-registration.xpc")
+		(%entitlement-is-present "com.apple.developer.identity-document-services.document-provider.mobile-document-types")
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.icloud.findmydeviced")
-		(require-any
-			(%entitlement-is-bool-true "com.apple.aosnotification.aosnotifyd-access")
-			(%entitlement-is-bool-true "com.apple.icloud.findmydeviced.access")
-		)
+		(global-name "com.apple.coreduetd")
+		(process-attribute is-apple-signed-executable)
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(global-name "com.apple.SystemConfiguration.PPPController-priv")
-		(%entitlement-is-present "com.apple.networking.vpn.configuration")
+		(signing-identifier "com.apple.Maps")
+		(require-any
+			(global-name "com.apple.PowerManagement.control")
+			(global-name "com.apple.assistant.analytics")
+			(global-name "com.apple.iokit.powerdxpc")
+			(global-name "com.apple.nanomaps.xpc.GeoServices.Navigation")
+			(global-name "com.apple.nanomaps.xpc.Navigation")
+			(global-name "com.apple.powerlog.plxpclogger.xpc")
+		)
 	)
 )
 (allow mach-lookup

 )
 (allow mach-lookup
 	(require-all
-		(require-any
-			(global-name "com.apple.ServicesPaymentAngel")
-			(global-name "com.apple.ServicesPaymentAngel.jetpackAssets")
-		)
-		(%entitlement-is-present "com.apple.private.applemediaservices")
+		(global-name "com.apple.SystemConfiguration.PPPController-priv")
+		(%entitlement-is-present "com.apple.networking.vpn.configuration")
 	)
 )
 (allow mach-lookup

 		(global-name "com.apple.TextInput.preferences")
 		(global-name "com.apple.TextInput.rdt")
 		(global-name "com.apple.TextInput.shortcuts")
-		(global-name "com.apple.ThreadNetwork.xpc")
 		(global-name "com.apple.UIKit.KeyboardManagement.hosted")
 		(global-name "com.apple.UIKit.OverlayUI.services")
 		(global-name "com.apple.UIKit.SecureControlService")
```
