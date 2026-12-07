## iMessage

> `/System/Library/Messages/PlugIns/iMessage.imservice/iMessage`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__swift5_typeref`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-1491.300.74.2.4
-  __TEXT.__text: 0x1211b4
+1491.300.74.2.6
+  __TEXT.__text: 0x1211f4
   __TEXT.__auth_stubs: 0x2760
-  __TEXT.__objc_stubs: 0xfb40
-  __TEXT.__objc_methlist: 0x38f8
+  __TEXT.__objc_stubs: 0xfb20
+  __TEXT.__objc_methlist: 0x38f0
   __TEXT.__const: 0x16c8
-  __TEXT.__gcc_except_tab: 0x98e0
+  __TEXT.__gcc_except_tab: 0x98d4
   __TEXT.__cstring: 0x4479
-  __TEXT.__oslogstring: 0x1d0db
+  __TEXT.__oslogstring: 0x1d16b
   __TEXT.__objc_classname: 0x9af
-  __TEXT.__objc_methname: 0x16f0f
+  __TEXT.__objc_methname: 0x16e4f
   __TEXT.__objc_methtype: 0x3b78
   __TEXT.__ustring: 0x4
   __TEXT.__swift5_typeref: 0xf86

   __TEXT.__swift5_builtin: 0x78
   __TEXT.__swift5_mpenum: 0x38
   __TEXT.__swift5_protos: 0x8
-  __TEXT.__unwind_info: 0x2ef8
+  __TEXT.__unwind_info: 0x2ef0
   __TEXT.__eh_frame: 0x1e48
   __DATA_CONST.__const: 0x5760
   __DATA_CONST.__cfstring: 0x3f80

   __DATA_CONST.__objc_arrayobj: 0x60
   __DATA_CONST.__objc_doubleobj: 0x20
   __DATA_CONST.__auth_got: 0x13c0
-  __DATA_CONST.__got: 0x13a8
+  __DATA_CONST.__got: 0x13b0
   __DATA_CONST.__auth_ptr: 0x3d8
   __DATA.__objc_const: 0x4dc8
-  __DATA.__objc_selrefs: 0x46b0
+  __DATA.__objc_selrefs: 0x46a8
   __DATA.__objc_ivar: 0x29c
   __DATA.__objc_data: 0x1138
   __DATA.__data: 0x12f0

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 2661
-  Symbols:   996
+  Functions: 2660
+  Symbols:   997
   CStrings:  5664
 
Symbols:
+ _OBJC_CLASS_$_IMDIDSIDCanonicalizationRule
CStrings:
+ "Dropping group message payload of type %@ because its sender %@ is not in its from participants: %@"
+ "Dropping message because its sender %@ is not in its participant list. participants: %@"
+ "isSender:listedInParticipants:"
- "_setReplyToGUIDForMessage:messageDictionary:"
- "bestCandidateGroupChatWithFromIdentifier:toIdentifier:displayName:participants:updatingToLatestiMessageGroupID:sortedIdentifiers:serviceName:shouldUpdateExistingGroupID:"
- "setReplyToMessageGUID: %@ for message: %@"
```
