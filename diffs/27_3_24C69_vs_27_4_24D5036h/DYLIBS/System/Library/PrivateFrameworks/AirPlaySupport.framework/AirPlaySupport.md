## AirPlaySupport

> `/System/Library/PrivateFrameworks/AirPlaySupport.framework/AirPlaySupport`

```diff

-1015.8.1.0.0
-  __TEXT.__text: 0xcdbb0
+1025.2.1.0.0
+  __TEXT.__text: 0xce0c8
   __TEXT.__objc_methlist: 0x374
   __TEXT.__const: 0x1d20
   __TEXT.__dlopen_cstrs: 0x158
   __TEXT.__gcc_except_tab: 0x368
-  __TEXT.__cstring: 0x341b9
+  __TEXT.__cstring: 0x343de
   __TEXT.__oslogstring: 0x252
-  __TEXT.__unwind_info: 0x1e30
+  __TEXT.__unwind_info: 0x1e38
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   - /usr/lib/libobjc.A.dylib
   Functions: 2647
   Symbols:   5019
-  CStrings:  4490
+  CStrings:  4512
 
Symbols:
+ _FigSignalErrorAt3
- _FigSignalErrorAtGM
Functions:
~ _hoseControllerMulticastAPAT_Flush : 492 -> 544
~ _hoseControllerMulticastAPAT_NotifyFlushCompleteForHose : 276 -> 552
~ _hoseControllerTCP_NotifyFlushCompleteForHose : 296 -> 516
~ _APSSharedRingBuffer_CreateWithBufferAndState : 652 -> 820
~ _APSSharedRingBuffer_Create : 980 -> 1032
~ _APSDataPacerBitRateReset : 260 -> 340
~ _hoseControllerAPAT_NotifyFlushCompleteForHose : 236 -> 472
~ _APSAudioFormatDescriptionCreateWithAudioFormatIndex : 776 -> 816
~ _APSAudioFormatDescriptionListCreate : 432 -> 456
~ _APSAPAPExtensionConvertLoudnessInfoDictLoudnessParametersToBBuf : 536 -> 692
CStrings:
+ "%s%s%s signalled err=%d (%s) (%s) at %s:%d"
+ "-108"
+ "-6705"
+ "-877"
+ "-878"
+ "-879"
+ "-880"
+ "APSAPAPExtensionLoudnessInfoUtils.c"
+ "APSAudioFormatDescription.c"
+ "APSAudioFormatDescriptionList.c"
+ "APSSharedRingBuffer.c"
+ "Could not allocate APSAudioFormatDescription"
+ "Could not allocate APSAudioFormatDescriptionList"
+ "Failed to create bufferMemObject"
+ "Failed to create stateMemObject"
+ "bufferMemory region maps to NULL"
+ "bufferMemorySize is zero"
+ "kCMBaseObjectError_AllocationFailed"
+ "loudness key missing"
+ "sample peak key missing"
+ "stateMemObject maps to NULL"
+ "stateMemoryLength < sizeof(RingState)"
+ "true peak key missing"
- "%s signalled err=%d at <>:%d"
```
