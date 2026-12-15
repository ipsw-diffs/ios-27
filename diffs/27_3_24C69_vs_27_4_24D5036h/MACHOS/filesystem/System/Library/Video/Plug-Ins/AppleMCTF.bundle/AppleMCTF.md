## AppleMCTF

> `/System/Library/Video/Plug-Ins/AppleMCTF.bundle/AppleMCTF`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__cstring`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA.__objc_selrefs`
- `__DATA.__data`

```diff

-913.72.1.0.0
-  __TEXT.__text: 0x892cc
+913.75.1.0.0
+  __TEXT.__text: 0x89328
   __TEXT.__auth_stubs: 0xdc0
   __TEXT.__objc_stubs: 0x20
   __TEXT.__init_offsets: 0x4
Functions:
~ sub_75f58 : 208 -> 220
~ sub_76028 -> sub_76034 : 248 -> 280
~ sub_76140 -> sub_7616c : 36 -> 52
~ sub_76164 -> sub_761a0 : 208 -> 240
CStrings:
+ "18:41:31"
+ "913.75.1"
+ "Dec 11 2026"
- "20:37:03"
- "913.72.1"
- "Nov 17 2026"
```
