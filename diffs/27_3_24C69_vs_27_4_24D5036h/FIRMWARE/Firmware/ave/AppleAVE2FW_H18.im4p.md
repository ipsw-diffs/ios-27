## AppleAVE2FW_H18.im4p

> `Firmware/ave/AppleAVE2FW_H18.im4p`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__chain_starts`
- `__DATA._rtk_patchbay`
- `__DATA._rtk_mtab`
- `__DATA.__const`

```diff

-  __TEXT.__text: 0x118580
+  __TEXT.__text: 0x118600
   __TEXT.__const: 0x17494
-  __TEXT.__cstring: 0x19afc
+  __TEXT.__cstring: 0x19b36
   __TEXT.__init_offsets: 0x0
   __TEXT.__chain_starts: 0x18
   __DATA._rtk_patchbay: 0x211
-  __DATA.__data: 0x15a0
+  __DATA.__data: 0x15a8
   __DATA._rtk_mtab: 0x2d0
   __DATA.__const: 0x4740
   __DATA._rtk_power: 0x3b8

   __DATA.__zerofill: 0xc6860
   Functions: 1298
   Symbols:   1800
-  CStrings:  2882
+  CStrings:  2883
 
Functions:
~ __ZN11RateControl21estimateTranscodeBitsER10FrameStats : 468 -> 556
~ _exp2f : 168 -> 176
~ _pow : 1168 -> 1200
CStrings:
+ "%s::%s:%d %p (%lld %lld) no CAVLC bits, ratio not updated"
+ "9013.60.1"
- "9013.59.1"
```
