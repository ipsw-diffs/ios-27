## AppleProResHWDecoder.videodecoder

> `/System/Library/VideoDecoders/AppleProResHWDecoder.videodecoder`

```diff

 602.0.0.0.0
-  __TEXT.__text: 0x21b58
-  __TEXT.__gcc_except_tab: 0x494
+  __TEXT.__text: 0x21e88
+  __TEXT.__gcc_except_tab: 0x498
   __TEXT.__const: 0x743e0
-  __TEXT.__cstring: 0x131f
-  __TEXT.__oslogstring: 0x4888
+  __TEXT.__cstring: 0x1349
+  __TEXT.__oslogstring: 0x4a1e
   __TEXT.__unwind_info: 0x450
   __TEXT.__auth_stubs: 0x0
   __DATA_CONST.__weak_got: 0x8

   - /System/Library/PrivateFrameworks/CoreAnalytics.framework/CoreAnalytics
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libc++.1.dylib
-  Functions: 545
+  Functions: 549
   Symbols:   581
-  CStrings:  433
+  CStrings:  439
 
CStrings:
+ "ERROR AppleProResHW (0x%x): %d: %s(): GetDecodeChunkInfo failed (%d) for RAW\n"
+ "ERROR AppleProResHW (0x%x): %d: %s(): GetSubFrameSliceInfo failed (%d) for YCbCr\n"
+ "ERROR AppleProResHW (0x%x): %d: %s(): Slice data for subframe %d picture %d exceeds frameSize %u\n"
+ "ERROR AppleProResHW (0x%x): %d: %s(): number of subframes (%d) exceeds maximum limit\n"
+ "ERROR AppleProResHW: %d: %s(): failed to make subframe Id=%d\n"
+ "ProResDecoder_GetSubFramePictureSliceInfo"
```
