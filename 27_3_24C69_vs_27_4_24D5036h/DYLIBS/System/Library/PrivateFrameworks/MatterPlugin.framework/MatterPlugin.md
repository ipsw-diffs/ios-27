## MatterPlugin

> `/System/Library/PrivateFrameworks/MatterPlugin.framework/MatterPlugin`

```diff

-93.3.1.0.0
-  __TEXT.__text: 0x4beec
+93.4.1.0.0
+  __TEXT.__text: 0x4bfcc
   __TEXT.__objc_methlist: 0x4b04
-  __TEXT.__const: 0x110
+  __TEXT.__const: 0x118
   __TEXT.__cstring: 0x1480
-  __TEXT.__oslogstring: 0x6019
+  __TEXT.__oslogstring: 0x6045
   __TEXT.__gcc_except_tab: 0x1c50
   __TEXT.__unwind_info: 0x12f0
   __TEXT.__objc_stubs: 0x0

   - /usr/lib/libobjc.A.dylib
   Functions: 1745
   Symbols:   2809
-  CStrings:  637
+  CStrings:  638
 
Functions:
~ -[MTRPluginProtobufOverModernTransport _sendMessageToRemotePeer:peerDestination:timeout:] : 976 -> 980
~ -[MTRPluginResidentClientSession initWithTransport:workQueue:sessionID:homeID:peerAddress:] : 524 -> 648
~ -[MTRPluginResidentClientSession _sendMessageToHomeWithID:messageType:pbCodable:timeout:metric:errorBlock:replyBlock:] : 952 -> 1048
CStrings:
+ "%@ Attempting to send message %@ type %d (%@) size %lu to homeID: %@"
+ "%@ Created session for peer: %{private}@"
+ "%@ device nodeID %@ relaying coalesced attribute report (%lu entries, %lu in-flight)"
- "%@ Attempting to send message %@ to homeID: %@, destination: %{private}@"
- "%@ device %@ relaying coalesced attribute report (%lu entries, %lu in-flight)"
```
