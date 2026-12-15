## inboxupdaterd

> Group: ⬆️ Updated

```diff

 
 (deny file-ioctl)
 (allow file-ioctl
-	(ioctl-command (_IO "h" 4))
+	(ioctl-command (_IO "h" 4) TIOCSCTTY)
 )
 
 (deny generic-issue-extension)

 
 (deny process-exec*)
 (allow process-exec*
-	(literal "/usr/sbin/tcpdump")
+	(require-any
+		(literal "/usr/bin/atos")
+		(literal "/usr/sbin/tcpdump")
+	)
 )
 
 (deny socket-ioctl)

 		SYS_munmap
 		SYS_mprotect
 		SYS_madvise
+		SYS_dup2
 		SYS_fcntl
 		SYS_select
 		SYS_fsync
```
