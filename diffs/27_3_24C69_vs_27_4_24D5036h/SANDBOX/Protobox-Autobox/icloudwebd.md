## icloudwebd

> Group: ⬆️ Updated

```diff

 (deny mach-lookup
 	(require-all
 		(global-name "com.apple.dt.testmanagerd.uiprocess")
+		(require-not (global-name "com.apple.biome.access.user"))
 		(require-not (global-name "com.apple.linkd.registry"))
+		(require-not (global-name "com.apple.ManagedSettingsAgent.publisher"))
 		(require-not (global-name "com.apple.identityservicesd.idquery.embedded.auth"))
 		(require-not (global-name "com.apple.symptom_diagnostics"))
 		(require-not (global-name "com.apple.cdp.daemon"))
 		(require-not (global-name "com.apple.mobileassetd.v2"))
+		(require-not (global-name "com.apple.coreduetd.knowledge"))
+		(require-not (global-name "com.apple.inputanalyticsd"))
+		(require-not (global-name "com.apple.frontboard.systemappservices"))
 		(require-not (global-name "com.apple.intelligenceplatform.EntityResolution"))
 		(require-not (global-name "com.apple.mobile.keybagd.UserManager.xpc"))
+		(require-not (global-name "com.apple.businessservicesd"))
+		(require-not (global-name "com.apple.lsd.xpc"))
 		(require-not (global-name "com.apple.apsd"))
 		(require-not (global-name "com.apple.kvsd"))
+		(require-not (global-name "com.apple.biome.PublicStreamAccessService"))
 		(require-not (global-name "com.apple.assistant.cdm"))
 		(require-not (global-name "com.apple.bird"))
 		(require-not (global-name "com.apple.idsremoteurlconnectionagent.embedded.auth"))
+		(require-not (global-name "com.apple.dmd.emergency-mode"))
+		(require-not (global-name "com.apple.geod"))
 		(require-not (global-name "com.apple.commcenter.coretelephony.xpc"))
+		(require-not (global-name "com.apple.telephonyutilities.callservicesdaemon.callcapabilities"))
 		(require-not (global-name "com.apple.timed.xpc"))
+		(require-not (global-name "com.apple.telephonyutilities.callservicesdaemon.callstatecontroller"))
+		(require-not (global-name "com.apple.StatusKit.subscribe"))
 		(require-not (global-name "com.apple.aa.daemon.xpc"))
 		(require-not (global-name "com.apple.intelligenceplatform.View"))
 		(require-not (global-name "com.apple.mobileasset.autoasset"))
 		(require-not (global-name "com.apple.privacyaccountingd"))
+		(require-not (global-name "com.apple.contacts.poster.api"))
+		(require-not (global-name "com.apple.synapse.backlink-service"))
+		(require-not (global-name "com.apple.ScreenTimeAgent.communication"))
+		(require-not (global-name "com.apple.ScreenTimeSettingsAgent.private"))
+		(require-not (global-name "com.apple.telephonyutilities.callservicesdaemon.conversationmanager"))
+		(require-not (global-name "com.apple.webprivacyd"))
 		(require-not (global-name "com.apple.mediaanalysisd.embeddingstore"))
 		(require-not (global-name "com.apple.siri.uaf.subscription.service"))
 		(require-not (global-name "com.apple.proactive.PersonalizationPortrait.Contact"))
 		(require-not (global-name "com.apple.mediaanalysisd.service.public"))
 		(require-not (global-name "com.apple.gpumemd.source"))
 		(require-not (global-name "com.apple.nesessionmanager.content-filter"))
+		(require-not (global-name "com.apple.remindd"))
+		(require-not (global-name "com.apple.corerecents.recentsd"))
+		(require-not (global-name "com.apple.familycircle.agent"))
+		(require-not (global-name "com.apple.dmd.policy"))
+		(require-not (global-name "com.apple.ScreenTimeAgent.private"))
+		(require-not (global-name "com.apple.contactsd"))
 		(require-not (xpc-service-name "com.apple.MTLCompilerService"))
+		(require-not (global-name "com.apple.ABDatabaseDoctor"))
 		(require-not (system-attribute developer-mode))
 	)
 )

 			SYS_terminate_with_payload
 			SYS_abort_with_payload
 			SYS_os_fault_with_payload
+			SYS_kqueue_workloop_ctl
 			SYS_memorystatus_available_memory
 			SYS_preadv
 			SYS_pwritev

 		io_connect_method
 		io_connect_async_method
 		io_connect_set_notification_port_64
+		io_service_add_interest_notification_64
 		io_registry_entry_get_registry_entry_id
 		io_server_version
 		io_service_get_matching_service_bin
```
