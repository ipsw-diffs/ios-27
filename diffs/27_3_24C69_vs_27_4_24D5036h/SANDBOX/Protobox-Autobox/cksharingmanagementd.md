## cksharingmanagementd

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.mobile.keybagd.UserManager.xpc"))
 		(require-not (global-name "com.apple.idsremoteurlconnectionagent.embedded.auth"))
 		(require-not (require-any
+			(global-name "com.apple.cloudkit.audience-provider.com.apple.cksharing.lab")
 			(global-name "com.apple.cloudkit.audience-provider.com.apple.family")
 			(global-name "com.apple.cloudkit.audience-provider.com.apple.home")
 			(global-name "com.apple.cloudkit.audience-provider.com.apple.people.circles")
 		))
-		(require-not (global-name "com.apple.cloudd"))
 		(require-not (global-name "com.apple.identityservicesd.embedded.auth"))
+		(require-not (global-name "com.apple.cloudd"))
+		(require-not (global-name "com.apple.CoreServices.coreservicesd"))
 		(require-not (system-attribute developer-mode))
 	)
 )
```
