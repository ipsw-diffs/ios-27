## com.apple.driver.AppleM2ScalerCSCDriver

> `com.apple.driver.AppleM2ScalerCSCDriver`

```diff

-200.75.0.0.0
+200.80.0.0.0
   __TEXT.__const: 0xc31d0
-  __TEXT.__cstring: 0x2595b
-  __TEXT_EXEC.__text: 0x142870
+  __TEXT.__cstring: 0x259f3
+  __TEXT_EXEC.__text: 0x142cc8
   __TEXT_EXEC.__auth_stubs: 0xbf0
   __DATA.__data: 0x22388
   __DATA.__common: 0x2738
   __DATA.__bss: 0x2134
   __DATA_CONST.__mod_init_func: 0x698
   __DATA_CONST.__mod_term_func: 0x670
-  __DATA_CONST.__const: 0x2ad60
+  __DATA_CONST.__const: 0x2ae30
   __DATA_CONST.__kalloc_type: 0x4e80
   __DATA_CONST.__kalloc_var: 0x13b0
   __DATA_CONST.__auth_got: 0x5f8
   __DATA_CONST.__got: 0xb8
   __DATA_CONST.__auth_ptr: 0x88
-  Functions: 10311
+  Functions: 10338
   Symbols:   0
-  CStrings:  3739
+  CStrings:  3742
 
Functions:
+ sub_fffffe000916ce88
+ sub_fffffe0009171990
+ sub_fffffe0009173028
+ sub_fffffe0009183768
+ sub_fffffe0009198710
~ __ZN23AppleM2ScalerCSCHalMSR824validateAddressingFormatEP18M2ScalerCSCRequest : 2124 -> 2668
+ sub_fffffe000919acec
+ sub_fffffe000919e2a8
+ sub_fffffe00091a8060
+ sub_fffffe00091b2694
+ sub_fffffe00091bfea8
+ sub_fffffe00091c2718
+ sub_fffffe00091cfcd4
+ sub_fffffe00091d64f0
+ sub_fffffe00091db168
~ __ZNK19AppleM2ScalerCSCHal18validateDimensionsE19DestinationOrSourceP18M2ScalerCSCRequest : 936 -> 1124
+ sub_fffffe00091e34e8
+ sub_fffffe00091e6108
+ sub_fffffe00091ebd94
+ sub_fffffe000921801c
+ sub_fffffe000921f0f4
+ sub_fffffe0009225b24
+ sub_fffffe0009240408
+ sub_fffffe0009250e68
+ sub_fffffe0009257c18
+ sub_fffffe00092655cc
+ sub_fffffe000926e380
+ sub_fffffe000926ebb4
+ __ZN23AppleM2ScalerCSCHalMSR824validateAddressingFormatEP18M2ScalerCSCRequest.cold.1
CStrings:
+ "%s %s DMA stride %llu exceeds %u\n"
+ "%s pitch exceeds the %u byte DMA stride register: luma=%u chroma=%u alpha=%u\n"
+ "Pix Format %s not supported for tiling\n"
```
