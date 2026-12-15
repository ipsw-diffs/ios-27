## pebbleplayd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.mobilegestalt.xpc"))
 		(require-not (global-name "com.apple.lsd.icons"))
 		(require-not (global-name "com.apple.iap2d.xpc"))
+		(require-not (global-name "com.apple.intelligenceflow.uiContext"))
 		(require-not (global-name "com.apple.mobile.installd"))
 		(require-not (global-name "com.apple.lsd.mapdb"))
 		(require-not (global-name "com.apple.trustd"))

 		(require-not (global-name "com.apple.mobile.keybagd.UserManager.xpc"))
 		(require-not (global-name "com.apple.iconservices"))
 		(require-not (global-name "com.apple.lsd.xpc"))
+		(require-not (global-name "com.apple.backboard.hid-services.xpc"))
 		(require-not (global-name "com.apple.accountsd.accountmanager"))
 		(require-not (global-name "com.apple.mobile.usermanagerd.xpc"))
 		(require-not (global-name "com.apple.coremedia.routediscoverer.xpc"))

 		io_service_get_matching_services_bin
 		io_registry_entry_get_property_bin_buf
 		mach_port_request_notification
+		mach_port_extract_right
 		mach_port_set_attributes
 		mach_port_get_context_from_user
 		mach_port_is_connection_for_service
```
