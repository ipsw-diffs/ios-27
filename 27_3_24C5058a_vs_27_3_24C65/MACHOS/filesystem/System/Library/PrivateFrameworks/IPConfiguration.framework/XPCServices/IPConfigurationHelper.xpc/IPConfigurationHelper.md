## IPConfigurationHelper

> `/System/Library/PrivateFrameworks/IPConfiguration.framework/XPCServices/IPConfigurationHelper.xpc/IPConfigurationHelper`

### Sections with Same Size but Changed Content

- `__TEXT.__unwind_info`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

 557.60.4.0.0
-  __TEXT.__text: 0x7548
-  __TEXT.__auth_stubs: 0x5c0
-  __TEXT.__objc_stubs: 0x640
-  __TEXT.__objc_methlist: 0x2cc
+  __TEXT.__text: 0x7c3c
+  __TEXT.__auth_stubs: 0x640
+  __TEXT.__objc_stubs: 0x7a0
+  __TEXT.__objc_methlist: 0x2f4
   __TEXT.__const: 0x40
-  __TEXT.__cstring: 0x22b
-  __TEXT.__objc_methname: 0x91b
-  __TEXT.__oslogstring: 0x81e
+  __TEXT.__cstring: 0x246
+  __TEXT.__objc_methname: 0x9a3
+  __TEXT.__oslogstring: 0x8a9
   __TEXT.__objc_classname: 0x9d
-  __TEXT.__objc_methtype: 0x5a5
+  __TEXT.__objc_methtype: 0x5b1
   __TEXT.__unwind_info: 0xe0
   __DATA_CONST.__const: 0x98
-  __DATA_CONST.__cfstring: 0x2a0
+  __DATA_CONST.__cfstring: 0x320
   __DATA_CONST.__objc_classlist: 0x10
   __DATA_CONST.__objc_protolist: 0x28
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x8
   __DATA_CONST.__objc_superrefs: 0x10
+  __DATA_CONST.__objc_intobj: 0x18
   __DATA_CONST.__objc_arraydata: 0x30
   __DATA_CONST.__objc_arrayobj: 0x48
-  __DATA_CONST.__auth_got: 0x2e8
+  __DATA_CONST.__auth_got: 0x328
   __DATA_CONST.__got: 0xc0
-  __DATA.__objc_const: 0x438
-  __DATA.__objc_selrefs: 0x2c8
-  __DATA.__objc_ivar: 0xc
+  __DATA.__objc_const: 0x468
+  __DATA.__objc_selrefs: 0x318
+  __DATA.__objc_ivar: 0x10
   __DATA.__objc_data: 0xa0
   __DATA.__data: 0x1e0
   __DATA.__bss: 0x10

   - /System/Library/Frameworks/SystemConfiguration.framework/SystemConfiguration
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 40
-  Symbols:   129
-  CStrings:  237
+  Functions: 45
+  Symbols:   138
+  CStrings:  256
 
Symbols:
+ _CFStringCreateWithSubstring
+ _CFStringFind
+ _CFStringHasSuffix
+ _OBJC_CLASS_$_NSConstantIntegerNumber
+ _OBJC_CLASS_$_NSURLComponents
+ __SC_CFStringIsValidDNSName
+ _inet_aton
+ _objc_alloc_init
+ _objc_retain_x23
+ _objc_retain_x28
- _OBJC_CLASS_$_NSURL
CStrings:
+ "."
+ "@\"NSString\""
+ "IPConfigurationHelper"
+ "T@\"NSString\",C,N,V_fetchHost"
+ "URL"
+ "User-Agent"
+ "_fetchHost"
+ "absoluteString"
+ "caseInsensitiveCompare:"
+ "failed to construct PvD fetch URL"
+ "fetchHost"
+ "host"
+ "https"
+ "i"
+ "originalRequest"
+ "port"
+ "rejecting PvD ID that isn't a valid hostname"
+ "rejecting PvD redirect to a different host, port, or scheme"
+ "scheme"
+ "setFetchHost:"
+ "setHost:"
+ "setPath:"
+ "setScheme:"
- "%s%@%s"
- "URLWithString:"
- "https://"
- "stringWithFormat:"
```
