## AudioToolboxCore

> `/System/Library/PrivateFrameworks/AudioToolboxCore.framework/AudioToolboxCore`

```diff

-1638.308.0.0.0
-  __TEXT.__text: 0x30d220
+1638.308.1.0.0
+  __TEXT.__text: 0x30d2a4
   __TEXT.__realtime: 0x3939c
   __TEXT.__objc_methlist: 0x3c94
   __TEXT.__const: 0x2466a
   __TEXT.__dlopen_cstrs: 0x560
   __TEXT.__gcc_except_tab: 0x27340
-  __TEXT.__cstring: 0x217e6
+  __TEXT.__cstring: 0x219d7
   __TEXT.__oslogstring: 0x15fa3
   __TEXT.__dof_AudioTool: 0x4f1
   __TEXT.__dof_AUHosting: 0x432

   - /usr/lib/libxml2.2.dylib
   Functions: 12402
   Symbols:   19766
-  CStrings:  6849
+  CStrings:  6855
 
Symbols:
+ __ZN13WAVEAudioFile17FindAssocDataNameEjPKhiRPKcRjS5_
- __ZN13WAVEAudioFile17FindAssocDataNameEjPKhiRPKcRj
Functions:
~ __ZN15FLACAudioStream15GeneratePacketsER27AudioFileStreamContinuation : 1956 -> 1960
~ __ZN13WAVEAudioFile13GetMarkerListEPjP19AudioFileMarkerListb : 592 -> 600
~ __ZN13WAVEAudioFile17FindAssocDataNameEjPKhiRPKcRj -> __ZN13WAVEAudioFile17FindAssocDataNameEjPKhiRPKcRjS5_ : 236 -> 324
~ __ZN13WAVEAudioFile13SetMarkerListEjPK19AudioFileMarkerList : 1352 -> 1348
~ __ZN13WAVEAudioFile17GetInfoDictionaryEP14CACFDictionary : 776 -> 808
~ _IAAReadTableOfContent : 480 -> 484
CStrings:
+ "PRECONDITION FAILURE (std::logic_error) [!mCookie.empty() is false]"
+ "PRECONDITION FAILURE (std::logic_error) [!mFileName.empty() is false]"
+ "PRECONDITION FAILURE (std::logic_error) [inCookie != nullptr is false]"
+ "PRECONDITION FAILURE (std::logic_error) [inCookieSize != 0 is false]"
+ "PRECONDITION FAILURE (std::logic_error) [inTapPoint < kTapPointCount is false]"
+ "PRECONDITION FAILURE (std::logic_error) [mClientFormat.mFormatID != 0 is false]"
+ "PRECONDITION FAILURE (std::logic_error) [mClientFormat.mFormatID != kAudioFormatLinearPCM is false]"
- "PRECONDITION FAILURE (std::logic_error)"
```
