## UserNotifications

> `/System/Library/Frameworks/UserNotifications.framework/UserNotifications`

```diff

 720.3.13.200.0
-  __TEXT.__text: 0x2f844
-  __TEXT.__objc_methlist: 0x37f8
+  __TEXT.__text: 0x2fddc
+  __TEXT.__objc_methlist: 0x3848
   __TEXT.__cstring: 0x3697
   __TEXT.__const: 0xd0
   __TEXT.__gcc_except_tab: 0x224
   __TEXT.__oslogstring: 0x2118
   __TEXT.__dlopen_cstrs: 0x8a
-  __TEXT.__unwind_info: 0xd80
+  __TEXT.__unwind_info: 0xd98
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_catlist: 0x68
   __DATA_CONST.__objc_protolist: 0xb0
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1ca8
+  __DATA_CONST.__objc_selrefs: 0x1ce0
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x138
   __DATA_CONST.__got: 0x3b8

   - /System/Library/PrivateFrameworks/SoftLinking.framework/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1370
-  Symbols:   2329
+  Functions: 1376
+  Symbols:   2335
   CStrings:  648
 
Symbols:
+ -[UNNotification(ClientSanitization) clientSanitizedNotification]
+ -[UNNotificationContent(ClientSanitization) clientSanitizedContent]
+ -[UNNotificationRequest(ClientSanitization) clientSanitizedRequest]
+ -[_UNNotificationCommunicationContext(ClientSanitization) clientSanitizedCommunicationContext]
+ -[_UNNotificationContact(ClientSanitization) clientSanitizedContact]
+ -[_UNNotificationContact(ClientSanitization) hasResolvedContactProperties]
+ __OBJC_$_CLASS_METHODS__UNNotificationContact(Private|ClientSanitization|UserNotifications_INPerson)
+ __OBJC_$_INSTANCE_METHODS_UNNotification(ClientSanitization)
+ __OBJC_$_INSTANCE_METHODS_UNNotificationContent(ClientSanitization|UserNotifications_INStartCallIntentIntent|UserNotifications_INSendMessageIntent|UserNotifications_INStartCallIntentIntent|UserNotifications_UNNotificationAttributedMessageContext)
+ __OBJC_$_INSTANCE_METHODS_UNNotificationRequest(ClientSanitization)
+ __OBJC_$_INSTANCE_METHODS__UNNotificationCommunicationContext(ClientSanitization|DEPRECATED)
+ __OBJC_$_INSTANCE_METHODS__UNNotificationContact(Private|ClientSanitization|UserNotifications_INPerson)
- __OBJC_$_CLASS_METHODS__UNNotificationContact(Private|UserNotifications_INPerson)
- __OBJC_$_INSTANCE_METHODS_UNNotification
- __OBJC_$_INSTANCE_METHODS_UNNotificationContent(UserNotifications_INStartCallIntentIntent|UserNotifications_INSendMessageIntent|UserNotifications_INStartCallIntentIntent|UserNotifications_UNNotificationAttributedMessageContext)
- __OBJC_$_INSTANCE_METHODS_UNNotificationRequest
- __OBJC_$_INSTANCE_METHODS__UNNotificationCommunicationContext(DEPRECATED)
- __OBJC_$_INSTANCE_METHODS__UNNotificationContact(Private|UserNotifications_INPerson)
```
