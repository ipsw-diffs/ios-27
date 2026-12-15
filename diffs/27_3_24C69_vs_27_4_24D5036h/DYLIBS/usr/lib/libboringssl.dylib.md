## libboringssl.dylib

> `/usr/lib/libboringssl.dylib`

```diff

-583.62.1.0.0
-  __TEXT.__text: 0xa3440
+583.80.6.0.0
+  __TEXT.__text: 0xa324c
   __TEXT.__objc_methlist: 0x1dc
-  __TEXT.__cstring: 0x12304
+  __TEXT.__cstring: 0x122cc
   __TEXT.__const: 0xff48
-  __TEXT.__oslogstring: 0x6b71
-  __TEXT.__gcc_except_tab: 0x28b4
+  __TEXT.__oslogstring: 0x6b8a
+  __TEXT.__gcc_except_tab: 0x289c
   __TEXT.__unwind_info: 0x25a0
   __TEXT.__eh_frame: 0x130
   __TEXT.__objc_stubs: 0x0

   __TEXT.__objc_classname: 0x0
   __TEXT.__objc_methname: 0x0
   __TEXT.__objc_methtype: 0x0
-  __DATA_CONST.__const: 0xb9c0
+  __DATA_CONST.__const: 0xb998
   __DATA_CONST.__objc_classlist: 0x40
   __DATA_CONST.__objc_protolist: 0x48
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0xe0
+  __DATA_CONST.__objc_selrefs: 0xe8
   __DATA_CONST.__objc_superrefs: 0x20
   __DATA_CONST.__got: 0x0
   __AUTH_CONST.__const: 0x1968
   __AUTH_CONST.__cfstring: 0xe0
   __AUTH_CONST.__objc_const: 0x22e8
   __AUTH_CONST.__weak_auth_got: 0x8
-  __AUTH_CONST.__auth_got: 0xf48
+  __AUTH_CONST.__auth_got: 0xf40
   __AUTH.__objc_data: 0x140
   __AUTH.__data: 0x28
   __DATA.__objc_ivar: 0x330

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 3263
-  Symbols:   3845
-  CStrings:  3444
+  Functions: 3264
+  Symbols:   3842
+  CStrings:  3442
 
Symbols:
+ _CRYPTO_BUFFER_alloc
+ _objc_retainAutorelease
+ _uncompress2
- GCC_except_table64
- ___block_descriptor_64_e8_32r_e12_B24?0r*8Q16lr32l8u48l8
- ___boringssl_context_zlib_uncompress_data_block_invoke
- _inflate
- _inflateEnd
- _inflateInit_
Functions:
~ _OUTLINED_FUNCTION_9 : 32 -> 24
- _OUTLINED_FUNCTION_9
~ _boringssl_session_set_peer_verification_state_from_session : 1324 -> 1584
+ ___boringssl_context_new_session_handler_block_invoke.251
~ _OUTLINED_FUNCTION_1 : 24 -> 48
~ _OUTLINED_FUNCTION_1 : 20 -> 24
~ _OUTLINED_FUNCTION_1 : 28 -> 20
+ _OUTLINED_FUNCTION_1
~ ___boringssl_context_evaluate_trust_async_internal_block_invoke_2 : 820 -> 924
~ _OUTLINED_FUNCTION_6 : 20 -> 40
~ _OUTLINED_FUNCTION_6 : 44 -> 20
- _OUTLINED_FUNCTION_3
+ _OUTLINED_FUNCTION_20
~ _OUTLINED_FUNCTION_11 : 20 -> 12
+ _OUTLINED_FUNCTION_11
- _OUTLINED_FUNCTION_43
- _OUTLINED_FUNCTION_5
+ _CRYPTO_BUFFER_alloc
~ _boringssl_private_key_decrypt : 324 -> 344
~ _boringssl_helper_zlib_decompress_data : 604 -> 828
+ _OUTLINED_FUNCTION_5
~ _boringssl_context_zlib_uncompress_data : 1012 -> 592
- ___boringssl_context_zlib_uncompress_data_block_invoke
- ___boringssl_context_new_session_handler_block_invoke.252
+ _boringssl_session_set_peer_verification_state_from_session.cold.5
~ _boringssl_helper_copy_certificates_from_CRYPTO_BUFFERs.cold.1 : 140 -> 148
~ _boringssl_helper_copy_public_key_from_certificates.cold.1 : 140 -> 148
~ _boringssl_helper_create_sec_trust_with_certificates.cold.8 : 136 -> 144
~ _boringssl_helper_zlib_compress_data.cold.1 : 140 -> 148
~ _boringssl_helper_zlib_compress_data.cold.2 : 140 -> 148
~ _boringssl_helper_zlib_decompress_data.cold.1 : 140 -> 152
~ _boringssl_context_zlib_uncompress_data.cold.2 : 88 -> 152
CStrings:
+ "%{public}s(%d) %{public}s[%p] CRYPTO_BUFFER_alloc failed"
+ "%{public}s(%d) %{public}s[%p] Decompressed %lu of %zu bytes using %lu of %zu input bytes"
+ "%{public}s(%d) %{public}s[%p] Peer name is not valid UTF-8, not building a trust reference"
+ "%{public}s(%d) %{public}s[%p] Returning from internal verify block with result: %{bool}d (error %ld: %{public}s)"
+ "%{public}s(%d) %{public}s[%p] uncompress2 failed: %d"
- "%{public}s(%d) %{public}s[%p] Incorrect uncompressed length. Expected %zu, got %zu"
- "%{public}s(%d) %{public}s[%p] Returning from internal verify block with result: %{bool}d (%{public}@)"
- "%{public}s(%d) %{public}s[%p] Uncompressed data length exceeded buffer bounds"
- "%{public}s(%d) %{public}s[%p] Wrote decompressed certificate data"
- "%{public}s(%d) %{public}s[%p] inflateInit failed"
- "@ `"
- "boringssl_context_zlib_uncompress_data_block_invoke"
```
