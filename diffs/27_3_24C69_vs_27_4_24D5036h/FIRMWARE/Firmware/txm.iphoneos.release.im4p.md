## txm.iphoneos.release.im4p

> `Firmware/txm.iphoneos.release.im4p`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`
- `__DATA_CONST.__const`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__data`

```diff

   __TEXT.__chain_starts: 0x14
   __DATA_CONST.__const: 0xd5c8
   __DATA_CONST.__auth_ptr: 0x70
-  __TEXT_EXEC.__text: 0x49d98
+  __TEXT_EXEC.__text: 0x49de8
   __TEXT_EXEC.__exc: 0x8a0
   __TEXT_BOOT_EXEC.__text: 0x4060
   __TEXT_BOOT_EXEC.__bootcode: 0x278
Functions:
~ sub_fffffff01705e69c : 564 -> 572
~ sub_fffffff0170625e8 -> sub_fffffff0170625f0 : 904 -> 960
~ sub_fffffff01706553c -> sub_fffffff01706557c : 1484 -> 1500
CStrings:
+ "@(#)VERSION:Code Signing Monitor Image4 Module Version 7.0.0: Wed Dec  2 01:20:13 PST 2026; root:AppleImage4_txm-374~9523/libimage4_TXM/RELEASE_ARM64E"
+ "Code Signing Monitor Image4 Module Version 7.0.0: Wed Dec  2 01:20:13 PST 2026; root:AppleImage4_txm-374~9523/libimage4_TXM/RELEASE_ARM64E"
- "@(#)VERSION:Code Signing Monitor Image4 Module Version 7.0.0: Sat Nov 14 15:58:09 PST 2026; root:AppleImage4_txm-374~9389/libimage4_TXM/RELEASE_ARM64E"
- "Code Signing Monitor Image4 Module Version 7.0.0: Sat Nov 14 15:58:09 PST 2026; root:AppleImage4_txm-374~9389/libimage4_TXM/RELEASE_ARM64E"
```
