## _MusicKitInternal_AppIntents

> `/System/Library/PrivateFrameworks/_MusicKitInternal_AppIntents.framework/_MusicKitInternal_AppIntents`

```diff

-4026.300.21.0.0
-  __TEXT.__text: 0xc6004
+4026.410.13.1.0
+  __TEXT.__text: 0xc6d88
   __TEXT.__objc_methlist: 0x11c
-  __TEXT.__const: 0xc9f2
-  __TEXT.__cstring: 0x26be
-  __TEXT.__swift5_typeref: 0x38a0
-  __TEXT.__swift5_reflstr: 0x1d7d
-  __TEXT.__swift5_assocty: 0xe90
-  __TEXT.__constg_swiftt: 0x1590
-  __TEXT.__swift5_fieldmd: 0x1bac
+  __TEXT.__const: 0xcb82
   __TEXT.__oslogstring: 0x27f2
+  __TEXT.__swift5_typeref: 0x3904
+  __TEXT.__cstring: 0x25fe
+  __TEXT.__swift5_reflstr: 0x1d8d
+  __TEXT.__swift5_assocty: 0xe90
+  __TEXT.__constg_swiftt: 0x15d8
+  __TEXT.__swift5_fieldmd: 0x1bfc
   __TEXT.__swift5_protos: 0x24
-  __TEXT.__swift5_proto: 0xb1c
-  __TEXT.__swift5_types: 0x1f0
+  __TEXT.__swift5_proto: 0xb34
+  __TEXT.__swift5_types: 0x1f8
   __TEXT.__swift_as_entry: 0x350
   __TEXT.__swift_as_ret: 0x39c
   __TEXT.__swift_as_cont: 0x540
   __TEXT.__swift5_capture: 0x508
   __TEXT.__swift5_builtin: 0x28
   __TEXT.__swift5_mpenum: 0x18
-  __TEXT.__unwind_info: 0x39f0
-  __TEXT.__eh_frame: 0x6cd0
+  __TEXT.__unwind_info: 0x3a10
+  __TEXT.__eh_frame: 0x6cd8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_selrefs: 0x230
   __DATA_CONST.__objc_protorefs: 0x18
   __DATA_CONST.__got: 0x0
-  __AUTH_CONST.__const: 0x4ea8
+  __AUTH_CONST.__const: 0x4ee8
   __AUTH_CONST.__objc_const: 0x308
-  __AUTH_CONST.__auth_got: 0x1788
+  __AUTH_CONST.__auth_got: 0x17a8
   __AUTH.__objc_data: 0x100
   __AUTH.__data: 0x590
-  __DATA.__data: 0x2248
-  __DATA.__bss: 0x10720
+  __DATA.__data: 0x22b0
+  __DATA.__bss: 0x10a20
   __DATA.__common: 0x58
   __DATA_DIRTY.__data: 0xf98
   __DATA_DIRTY.__common: 0x20

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 6035
-  Symbols:   2236
+  Functions: 6056
+  Symbols:   2247
   CStrings:  428
 
Symbols:
+ _OBJC_CLASS_$_NSNumber
+ _associated conformance 28_MusicKitInternal_AppIntents0A16ItemSnippetModelV0F4TypeO0A15VideoCodingKeys019_22B59A278892E972D1P12D917A417C970LLOs0K3KeyAAs23CustomStringConvertible
+ _associated conformance 28_MusicKitInternal_AppIntents0A16ItemSnippetModelV0F4TypeO0A15VideoCodingKeys019_22B59A278892E972D1P12D917A417C970LLOs0K3KeyAAs28CustomDebugStringConvertible
+ _associated conformance 28_MusicKitInternal_AppIntents0A16ItemSnippetModelV0F4TypeO17ConcertCodingKeys019_22B59A278892E972D1P12D917A417C970LLOs0K3KeyAAs23CustomStringConvertible
+ _associated conformance 28_MusicKitInternal_AppIntents0A16ItemSnippetModelV0F4TypeO17ConcertCodingKeys019_22B59A278892E972D1P12D917A417C970LLOs0K3KeyAAs28CustomDebugStringConvertible
+ _symbolic _____ 28_MusicKitInternal_AppIntents0A16ItemSnippetModelV0F4TypeO0A15VideoCodingKeys019_22B59A278892E972D1P12D917A417C970LLO
+ _symbolic _____ 28_MusicKitInternal_AppIntents0A16ItemSnippetModelV0F4TypeO17ConcertCodingKeys019_22B59A278892E972D1P12D917A417C970LLO
+ _symbolic _____y_____G s22KeyedDecodingContainerV 28_MusicKitInternal_AppIntents0D16ItemSnippetModelV0I4TypeO0D15VideoCodingKeys019_22B59A278892E972D1S12D917A417C970LLO
+ _symbolic _____y_____G s22KeyedDecodingContainerV 28_MusicKitInternal_AppIntents0D16ItemSnippetModelV0I4TypeO17ConcertCodingKeys019_22B59A278892E972D1S12D917A417C970LLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 28_MusicKitInternal_AppIntents0D16ItemSnippetModelV0I4TypeO0D15VideoCodingKeys019_22B59A278892E972D1S12D917A417C970LLO
+ _symbolic _____y_____G s22KeyedEncodingContainerV 28_MusicKitInternal_AppIntents0D16ItemSnippetModelV0I4TypeO17ConcertCodingKeys019_22B59A278892E972D1S12D917A417C970LLO
CStrings:
+ "Generate a new music playlist"
+ "Generates a new music playlist, using a description of songs to add. Use this method when the user asks for a category or description of songs to add to the playlist, like an activity, mood, vibe or songs similar to another song, album or artist, rather than specific sets of songs to add.\nThis method should also be used if the user asks to modify an existing catalog playlist, which should then be provided in the referencePlaylist parameter.\nMake sure to pass along the user's instructions for what modifications to make in the content description."
- "Generate a new music playlist or update an existing playlist using a description of songs to add. Use this method when the user asks for a category or description of songs to add to the playlist, rather than specific sets of entities to add"
- "Generates a new music playlist, using a description of songs to add. Use this method when the user asks for a category or description of songs to add to the playlist, like an activity, mood or vibe, rather than specific sets of entities to add, such as songs or artists.\nThis method should also be used if the user asks to modify an existing catalog playlist, which should then be provided in the referencePlaylist parameter.\nMake sure to pass along the user's instructions for what modifications to make in the content description."
```
