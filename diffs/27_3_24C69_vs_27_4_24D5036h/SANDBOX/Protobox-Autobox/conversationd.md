## conversationd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.relevanced.AudioIntelligenceAvailability"))
 		(require-not (global-name "com.apple.DeviceConfigurationAgent.consumer.async"))
 		(require-not (global-name "com.apple.cloudd"))
+		(require-not (global-name "com.apple.siri.orchestration.capabilities"))
 		(require-not (global-name "com.apple.TextUnderstanding.process"))
 		(require-not (global-name "com.apple.distributed_notifications@1v3"))
 		(require-not (global-name "com.apple.SystemConfiguration.configd"))

 		SYS_recvmsg
 		SYS_sendmsg
 		SYS_recvfrom
+		SYS_accept
 		SYS_getsockname
 		SYS_access
 		SYS_crossarch_trap

 		SYS_connect
 		SYS_bind
 		SYS_setsockopt
+		SYS_listen
 		SYS_sigsuspend
 		SYS_gettimeofday
 		SYS_getsockopt
```
