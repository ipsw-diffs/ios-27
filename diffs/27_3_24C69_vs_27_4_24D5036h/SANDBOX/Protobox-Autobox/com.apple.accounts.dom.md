## com.apple.accounts.dom

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.SystemConfiguration.configd"))
 		(require-not (global-name "com.apple.linkd.autoShortcut"))
 		(require-not (global-name "com.apple.fontservicesd"))
+		(require-not (global-name "com.apple.photos.service"))
 		(require-not (global-name "com.apple.nehelper"))
 		(require-not (global-name "com.apple.pommesmld.pmldservice"))
 		(require-not (global-name "com.apple.privacyaccountingd"))

 		(require-not (global-name "com.apple.cfnetwork.cfnetworkagent"))
 		(require-not (global-name "com.apple.calaccessd.xpc"))
 		(require-not (global-name "com.apple.dnssd.service"))
+		(require-not (global-name "com.apple.FileCoordination"))
 		(require-not (global-name "com.apple.generativeexperiences.agentSessionStore"))
 		(require-not (global-name "com.apple.usymptomsd"))
 		(require-not (global-name "com.apple.contactsd.support"))

 		(require-not (xpc-service-name "com.apple.ImageIOXPCService"))
 		(require-not (xpc-service-name "com.apple.datamigrator"))
 		(require-not (xpc-service-name "com.apple.intents.intents-helper"))
-		(require-not (global-name "com.apple.FileCoordination"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (global-name "com.apple.AppSSO.service-xpc"))
 		(require-not (global-name "com.apple.ABDatabaseDoctor"))
 		(require-not (system-attribute developer-mode))

 		MSC__kernelrpc_mach_port_guard_trap
 		MSC_mach_generate_activity_id
 		MSC_task_name_for_pid
+		MSC_pid_for_task
 		MSC_mach_msg2_trap
 		MSC_thread_get_special_reply_port
 		MSC_swtch_pri

 		io_registry_entry_from_path
 		io_registry_entry_get_name
 		io_service_close
+		io_registry_entry_create_iterator
 		io_service_open_extended
 		io_connect_method
 		io_connect_async_method
+		io_connect_set_notification_port_64
 		io_registry_entry_get_registry_entry_id
 		io_server_version
 		io_service_get_matching_service_bin
```
