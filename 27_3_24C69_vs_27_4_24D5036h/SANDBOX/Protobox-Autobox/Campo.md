## Campo

> Group: ⬆️ Updated

```diff

 			(xpc-service-name "com.typeless.mobile.keyboard")
 			(xpc-service-name "com.wispr.flowapp.flowboard")
 		))
+		(require-not (require-any
+			(xpc-service-name "-.URLKeyboard.KeyboardExtension")
+			(xpc-service-name "cc.typex.app.keyboard")
+			(xpc-service-name "co.airapps.translatorkeyboard.keyboard")
+			(xpc-service-name "com.apple.popinput-ios.keyboard")
+			(xpc-service-name "com.catchingnow.madamada.keyboard")
+			(xpc-service-name "com.dsoffer.themathkeyboard.TheMathKeyboard")
+			(xpc-service-name "com.glasseagle.tamilkb.Classic")
+			(xpc-service-name "com.goodsnooze.MacWhisper.Keyboard")
+			(xpc-service-name "com.joanne.WordDeleteKeyboard.Keyboard")
+			(xpc-service-name "com.jordanhipwell.unichar.UniChar-Keyboard")
+			(xpc-service-name "com.michael.GeezKeyboard.Geez")
+			(xpc-service-name "com.raycast.ios.release.raycastKeyboard")
+			(xpc-service-name "com.runanywhere.RunAnywhere.RunAnywhereKeyboard")
+			(xpc-service-name "dev.jonathanliu.CupidlyApp.Rizzboard")
+			(xpc-service-name "hk.eduhk.typeduck.keyboard")
+			(xpc-service-name "im.cantonese.CantoneseIM.Keyboard")
+			(xpc-service-name "jrtv-projects.SnipKey.SnipKeyboard")
+		))
 		(require-not (xpc-service-name "com.apple.MTLCompilerService"))
 		(require-not (xpc-service-name "com.apple.OSLogService"))
 		(require-not (xpc-service-name "com.bytedance.ios.doubaoime.keyboardExtension"))

 		(require-not (xpc-service-name "com.apple.ctcategories.service"))
 		(require-not (xpc-service-name "com.apple.weatherkit.authservice"))
 		(require-not (xpc-service-name "com.apple.datadetectors.AddToRecentsService"))
-		(require-not (require-any
-			(xpc-service-name "-.URLKeyboard.KeyboardExtension")
-			(xpc-service-name "cc.typex.app.keyboard")
-			(xpc-service-name "co.airapps.translatorkeyboard.keyboard")
-			(xpc-service-name "com.apple.popinput-ios.keyboard")
-			(xpc-service-name "com.dsoffer.themathkeyboard.TheMathKeyboard")
-			(xpc-service-name "com.glasseagle.tamilkb.Classic")
-			(xpc-service-name "com.goodsnooze.MacWhisper.Keyboard")
-			(xpc-service-name "com.joanne.WordDeleteKeyboard.Keyboard")
-			(xpc-service-name "com.jordanhipwell.unichar.UniChar-Keyboard")
-			(xpc-service-name "com.michael.GeezKeyboard.Geez")
-			(xpc-service-name "com.raycast.ios.release.raycastKeyboard")
-			(xpc-service-name "com.runanywhere.RunAnywhere.RunAnywhereKeyboard")
-			(xpc-service-name "dev.jonathanliu.CupidlyApp.Rizzboard")
-			(xpc-service-name "hk.eduhk.typeduck.keyboard")
-			(xpc-service-name "im.cantonese.CantoneseIM.Keyboard")
-			(xpc-service-name "jrtv-projects.SnipKey.SnipKeyboard")
-		))
 		(require-not (xpc-service-name "com.apple.intents.intents-helper"))
 		(require-not (xpc-service-name "com.apple.Emporda.Emporda3PK"))
 		(require-any
```
