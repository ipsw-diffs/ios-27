## powerd

> Group: ⬆️ Updated

```diff

 		(require-not (iokit-registry-entry-class "AppleSmartBattery"))
 	)
 )
+(deny iokit-set-properties
+	(require-all
+		(iokit-property "TrustedBatteryDataRequest")
+		(require-not (iokit-registry-entry-class "AppleBatteryAuth"))
+	)
+)
 (deny iokit-set-properties
 	(require-all
 		(require-any
```
