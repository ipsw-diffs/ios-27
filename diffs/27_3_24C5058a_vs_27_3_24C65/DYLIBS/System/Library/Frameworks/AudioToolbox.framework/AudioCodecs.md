## AudioCodecs

> `/System/Library/Frameworks/AudioToolbox.framework/AudioCodecs`

### Sections with Same Size but Changed Content

- `__TEXT.__cstring`

```diff

 818.302.0.0.0
-  __TEXT.__text: 0x696890
+  __TEXT.__text: 0x6968ac
   __TEXT.__realtime: 0x1254
   __TEXT.__const: 0x33e14c
   __TEXT.__cstring: 0xfebc
-  __TEXT.__gcc_except_tab: 0x11fe4
+  __TEXT.__gcc_except_tab: 0x11fe8
   __TEXT.__oslogstring: 0x1bcea
   __TEXT.__ustring: 0x20
   __TEXT.__unwind_info: 0x9c68
Functions:
~ __ZN4apac12GlobalConfig11DeserializeER16TBitstreamReaderIjE : 6520 -> 6548
~ sub_1bdd8f50c -> sub_1bdd3f528 : 4 -> 8
~ __ZNK14ACMSADPCMCodec16ParseMagicCookieEPKvjP19adpcmwaveformat_tagP27AudioStreamBasicDescription : 296 -> 304
~ __ZN8LDMPSDec17doTemporalShapingEv : 1476 -> 1464
CStrings:
+ "18:14:01"
+ "Nov 14 2026"
- "20:32:02"
- "Nov 17 2026"
```
