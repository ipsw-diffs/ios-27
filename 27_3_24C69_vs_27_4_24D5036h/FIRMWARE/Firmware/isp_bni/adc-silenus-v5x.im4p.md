## adc-silenus-v5x.im4p

> `Firmware/isp_bni/adc-silenus-v5x.im4p`

### Sections with Same Size but Changed Content

- `__TEXT.__eh_frame`
- `__DATA.__const`
- `__DATA.__data`
- `__DATA.__data_copy`
- `__DATA._rtk_mtab`
- `__DATA.__mod_init_func`

```diff

-  __TEXT.__text: 0xb5d27c
-  __TEXT.__const: 0x8b7b14
-  __TEXT.__cstring: 0xaf77e
+  __TEXT.__text: 0xb5dbb0
+  __TEXT.__const: 0x8b7ba0
+  __TEXT.__cstring: 0xaf9ba
   __TEXT.__constructor: 0x0
   __TEXT.__init_offsets: 0x0
   __TEXT.__eh_frame: 0x1bc

   __DATA.__mod_init_func: 0x8
   __DATA._rtk_threads: 0x0
   __DATA.__zerofill: 0x5aeaf8
-  Functions: 9887
+  Functions: 9891
   Symbols:   0
-  CStrings:  19081
+  CStrings:  19089
 
CStrings:
+ "%s %s GMC inject 0x%08x ignored: no Pearl calibration on this device"
+ "19:51:01"
+ "CRT: CPCECalibManagerIR.cpp:%d [DSI] GMC inject: calibration restored\n"
+ "CRT: CPCECalibManagerIR.cpp:%d [DSI] GMC inject: projector rot%c %+d urad\n"
+ "Ch[%lu]: VIO INPUTDUMP section [offset %u size %u] exceeds cvdBufOut size %lu; dropping frame"
+ "Ch[%lu]: blobOutSize %u exceeds max %u, rejecting"
+ "Ch[%lu]: reserveOutSize %u / inputDumpSize %u exceeds max %u, rejecting"
+ "[DSI] GMC inject 0x%08x: unknown field %u, ignored"
+ "[DSI] GMC inject: distortion-center injection needs GMC-DC, not in this firmware, ignored"
- "21:50:42"
```
