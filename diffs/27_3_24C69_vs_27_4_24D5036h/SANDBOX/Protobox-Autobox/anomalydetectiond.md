## anomalydetectiond

> Group: ⬆️ Updated

```diff

 		(iokit-registry-entry-class "${ENTITLEMENT:com.apple.security.exception.iokit-user-client-class}")
 		(iokit-registry-entry-class "${ENTITLEMENT:com.apple.security.iokit-user-client-class}")
 		(iokit-registry-entry-class "AppleSPUFastpathDriverUserClient")
+		(iokit-registry-entry-class "IOHIDEventServiceFastPathUserClient")
 		(iokit-registry-entry-class "IOHIDLibUserClient")
 	)
 )

 		SYS_fstatat64
 		SYS_mkdirat
 		SYS_bsdthread_ctl
+		SYS_thread_selfusage
 		SYS_guarded_open_dprotected_np
 		SYS_guarded_write_np
 		SYS_guarded_pwrite_np

 		io_registry_entry_get_child_iterator
 		io_registry_entry_get_parent_iterator
 		io_service_close
+		io_connect_get_service
 		io_connect_map_memory
 		io_registry_get_root_entry
 		io_registry_entry_create_iterator
```
