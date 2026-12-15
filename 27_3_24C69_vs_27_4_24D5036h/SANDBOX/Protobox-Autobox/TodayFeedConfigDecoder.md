## TodayFeedConfigDecoder

> Group: ⬆️ Updated

```diff

 		MSC__kernelrpc_mach_port_request_notification_trap
 		MSC_mach_timebase_info_trap
 		MSC_mk_timer_create
-		MSC_mk_timer_arm)
+		MSC_mk_timer_arm
+		MSC_mk_timer_cancel
+		MSC_mk_timer_arm_leeway)
 )
 
 (deny syscall-mig)
 (allow syscall-mig
 	(kernel-mig-routine
 		host_info
+		host_get_io_master
 		host_get_clock_service
 		host_get_special_port
 		clock_get_time
```
