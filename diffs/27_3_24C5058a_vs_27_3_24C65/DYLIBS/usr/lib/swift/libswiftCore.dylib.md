## libswiftCore.dylib

> `/usr/lib/swift/libswiftCore.dylib`

```diff

 6.4.4.3.15
-  __TEXT.__text: 0x4b0b18
+  __TEXT.__text: 0x4b0eb4
   __TEXT.__lazy_helpers: 0x348
   __TEXT.__init_offsets: 0x18
   __TEXT.__objc_methlist: 0x1e54
-  __TEXT.__cstring: 0x12e65
+  __TEXT.__cstring: 0x12f85
   __TEXT.__const: 0xbb66b
   __TEXT.__oslogstring: 0xb7
   __TEXT.__gcc_except_tab: 0xd8

   - /usr/lib/libswiftPrespecialized.dylib
   Functions: 23279
   Symbols:   40234
-  CStrings:  2773
+  CStrings:  2778
 
Functions:
~ __ZN5swift22MetadataCacheEntryBaseIN12_GLOBAL__N_120FixedArrayCacheEntryEJiEE16doInitializationERNS_17MetadataWaitQueue6WorkerENS_15MetadataRequestE : 956 -> 1044
~ __ZL39vector_initializeBufferWithCopyOfBufferPN5swift17TargetValueBufferINS_9InProcessEEES3_PKNS_14TargetMetadataIS1_EE : 364 -> 344
~ __ZL14vector_destroyPN5swift11OpaqueValueEPKNS_14TargetMetadataINS_9InProcessEEE : 196 -> 176
~ __ZL25vector_initializeWithCopyPN5swift11OpaqueValueES1_PKNS_14TargetMetadataINS_9InProcessEEE : 276 -> 256
~ __ZL21vector_assignWithCopyPN5swift11OpaqueValueES1_PKNS_14TargetMetadataINS_9InProcessEEE : 276 -> 256
~ __ZL25vector_initializeWithTakePN5swift11OpaqueValueES1_PKNS_14TargetMetadataINS_9InProcessEEE : 276 -> 256
~ __ZL21vector_assignWithTakePN5swift11OpaqueValueES1_PKNS_14TargetMetadataINS_9InProcessEEE : 276 -> 256
~ __ZN5swift8Demangle9__runtime11TypeDecoderIN12_GLOBAL__N_122DecodedMetadataBuilderEE17decodeMangledTypeEPNS1_4NodeEjbb : 34456 -> 35412
CStrings:
+ "Builtin.FixedArray of %zd elements with stride %zu is too large to be representable\n"
+ "Tried to build a Builtin.FixedArray without metadata for the element type"
+ "type bound to a value generic parameter"
+ "type where a Builtin.FixedArray count is required"
+ "unresolved Builtin.FixedArray element type"
```
