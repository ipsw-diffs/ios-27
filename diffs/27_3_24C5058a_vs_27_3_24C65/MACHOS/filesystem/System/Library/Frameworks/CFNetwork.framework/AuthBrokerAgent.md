## AuthBrokerAgent

> `/System/Library/Frameworks/CFNetwork.framework/AuthBrokerAgent`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__got`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 3896.300.71.2.4
-  __TEXT.__text: 0x33ec
-  __TEXT.__auth_stubs: 0x620
+  __TEXT.__text: 0x334c
+  __TEXT.__auth_stubs: 0x600
   __TEXT.__objc_stubs: 0x140
   __TEXT.__objc_methlist: 0x184
   __TEXT.__const: 0x80
-  __TEXT.__gcc_except_tab: 0x238
-  __TEXT.__oslogstring: 0x4f5
+  __TEXT.__gcc_except_tab: 0x234
+  __TEXT.__oslogstring: 0x54a
   __TEXT.__cstring: 0x1fd
   __TEXT.__objc_methname: 0x278
   __TEXT.__objc_classname: 0x63

   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x10
-  __DATA_CONST.__auth_got: 0x320
+  __DATA_CONST.__auth_got: 0x310
   __DATA_CONST.__got: 0x90
   __DATA.__objc_const: 0x318
   __DATA.__objc_selrefs: 0x110

   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
   Functions: 92
-  Symbols:   127
-  CStrings:  120
+  Symbols:   125
+  CStrings:  121
 
Symbols:
- _CFNetworkProxyCredentialGetCredential
- _CFURLCredentialStorageRemoveCredentialForProtectionSpace
CStrings:
+ "Ignoring inbound viable credential %{public}@"
+ "Not prompting for a request that carries a viable credential %{public}@"
- "Vetting credential %@ %{public}@"
```
