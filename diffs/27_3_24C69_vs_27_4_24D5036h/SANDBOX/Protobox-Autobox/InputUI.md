## InputUI

> Group: ⬆️ Updated

```diff

 		(require-not (global-name "com.apple.accessibility.AXBackBoardServer"))
 		(require-not (global-name "com.apple.hangtracerd"))
 		(require-not (global-name "com.apple.iap2d.xpc"))
+		(require-not (require-any
+			(global-name "com.apple.remote-text-editing-legacy")
+			(global-name "com.apple.rti-screencontinuity")
+			(global-name "com.apple.sharing.remote-text-editing")
+		))
 		(require-not (global-name "com.apple.assistant.settings"))
 		(require-not (global-name "com.apple.UIKit.KeyboardManagement.hosted"))
 		(require-not (global-name "com.apple.PrototypeTools.domainserver"))

 		(require-not (global-name "com.apple.lsd.mapdb"))
 		(require-not (global-name "com.apple.TextInput.rdt"))
 		(require-not (global-name "com.apple.translation.text"))
+		(require-not (global-name "com.apple.bird.token"))
 		(require-not (global-name "com.apple.inputanalyticsd"))
 		(require-not (global-name "com.apple.inputservice.input-ui-host"))
 		(require-not (global-name "com.apple.frontboard.systemappservices"))

 		(require-not (global-name "com.apple.uikit.viewservice.com.apple.SafariViewService"))
 		(require-not (global-name "com.apple.accessibility.gax.backboard"))
 		(require-not (global-name "com.apple.assistant.cdm"))
+		(require-not (global-name "com.apple.bird"))
 		(require-not (global-name "com.apple.TextInput.preferences"))
 		(require-not (global-name "com.apple.SBUserNotification"))
 		(require-not (global-name "com.apple.mobile.usermanagerd.xpc"))

 			(global-name "com.apple.inputservice.keyboarduis")
 			(global-name "com.apple.inputservice.keyboarduiz")
 		))
-		(require-not (global-name "com.apple.quicklook.ThumbnailsAgent"))
+		(require-not (global-name "com.apple.handwritingd.pkanalytics"))
 		(require-not (global-name "com.apple.system.libinfo.muser"))
 		(require-not (global-name "com.apple.DocumentManagerUICore.Service.viewservice"))
 		(require-not (global-name "com.apple.appprotectiond.read"))
 		(require-not (global-name "com.apple.spotlight.IndexAgent"))
 		(require-not (global-name "com.apple.AuthenticationServices.AutoFill"))
-		(require-not (global-name "com.apple.spotlight.SearchAgent"))
-		(require-not (global-name "com.apple.handwritingd.pkanalytics"))
+		(require-not (global-name "com.apple.dmd.policy"))
+		(require-not (global-name "com.apple.containermanagerd.system"))
+		(require-not (global-name "com.apple.contactsd"))
 		(require-not (global-name "com.apple.generativeexperiences.externaltextcomposition"))
 		(require-not (global-name "com.apple.distributed_notifications@1v3"))
 		(require-not (global-name "com.apple.handwritingd.remoterecognition"))

 		(require-not (global-name "com.apple.mediaanalysisd.embeddingstore"))
 		(require-not (global-name "com.apple.stickers.api"))
 		(require-not (global-name "com.apple.usymptomsd"))
+		(require-not (global-name "com.apple.quicklook.ThumbnailsAgent"))
 		(require-not (global-name "com.apple.PowerManagement.control"))
 		(require-not (global-name "com.apple.ind.cloudfeatures"))
 		(require-not (global-name "com.apple.SystemConfiguration.NetworkInformation"))
 		(require-not (global-name "com.apple.accessories.externalaccessory-server"))
+		(require-not (global-name "com.apple.rti-stagertool"))
 		(require-not (global-name "com.apple.iphone.axserver-systemwide"))
 		(require-not (global-name "com.apple.imagent.embedded.auth"))
 		(require-not (global-name "com.apple.diagd"))

 		(require-not (global-name "com.apple.audio.AudioComponentRegistrar"))
 		(require-not (global-name "com.apple.security.octagon"))
 		(require-not (global-name "com.apple.contacts.CNContactsTestsEnvironmentServer"))
-		(require-not (global-name "com.apple.contactsd"))
+		(require-not (global-name "com.apple.spotlight.SearchAgent"))
 		(require-not (global-name "com.apple.debug.telemetry"))
 		(require-not (global-name "com.apple.backboard.hid.services"))
 		(require-not (global-name "com.apple.system.logger"))

 		(require-not (global-name "com.apple.analyticsd"))
 		(require-not (global-name "com.apple.identityservicesd.embedded.auth"))
 		(require-not (global-name "com.apple.swiftuitracingsupport.xpc"))
-		(require-not (global-name "com.apple.containermanagerd.system"))
-		(require-not (global-name "com.apple.dmd.policy"))
 		(require-not (global-name "com.apple.ABDatabaseDoctor"))
 		(require-not (global-name "com.apple.AccessibilityUIServer"))
 		(require-not (global-name "com.apple.AppSSO.service-xpc"))

 		thread_create_from_user
 		semaphore_create
 		semaphore_destroy
+		task_policy_set
 		task_set_exc_guard_behavior
 		task_create_identity_token
 		thread_suspend
```
