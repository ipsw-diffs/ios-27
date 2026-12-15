## askpermissiond

> Group: ⬆️ Updated

```diff

 		(iokit-registry-entry-class "AppleVideoToolboxParavirtualizationUserClient")
 		(iokit-registry-entry-class "IOGPUDeviceUserClient")
 		(iokit-registry-entry-class "IOSurfaceAcceleratorClient")
+		(iokit-registry-entry-class "IOSurfaceAcceleratorParavirtClient")
 		(iokit-registry-entry-class "IOSurfaceRootUserClient")
 	)
 )

 		MSC__kernelrpc_mach_port_guard_trap
 		MSC_mach_generate_activity_id
 		MSC_task_name_for_pid
+		MSC_pid_for_task
 		MSC_mach_msg2_trap
 		MSC_thread_get_special_reply_port
 		MSC_swtch_pri

 		io_iterator_next
 		io_registry_entry_from_path
 		io_service_close
+		io_registry_entry_create_iterator
 		io_service_open_extended
 		io_connect_method
 		io_connect_async_method
+		io_connect_set_notification_port_64
 		io_service_add_interest_notification_64
 		io_registry_entry_get_registry_entry_id
 		io_server_version
```
