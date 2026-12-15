## matd

> Group: ⬆️ Updated

```diff

 (allow syscall-unix
 	(syscall-number
 		SYS_exit
+		SYS_fork
 		SYS_read
 		SYS_write
 		SYS_open

 		mach_port_set_attributes
 		mach_port_get_context_from_user
 		mach_port_is_connection_for_service
+		mach_ports_register
 		task_info_from_user
 		task_get_special_port_from_user
 		task_set_special_port
```
