## libSystemDetermination.dylib

> `/System/Library/Frameworks/CoreTelephony.framework/Support/libSystemDetermination.dylib`

```diff

-13508.2.0.0.0
-  __TEXT.__text: 0x73164
-  __TEXT.__const: 0x4279
-  __TEXT.__gcc_except_tab: 0x5d08
-  __TEXT.__cstring: 0x3727
-  __TEXT.__oslogstring: 0xa30a
-  __TEXT.__unwind_info: 0x2578
+13513.1.0.0.0
+  __TEXT.__text: 0x73e34
+  __TEXT.__const: 0x4289
+  __TEXT.__gcc_except_tab: 0x5d40
+  __TEXT.__cstring: 0x3234
+  __TEXT.__oslogstring: 0xa77e
+  __TEXT.__unwind_info: 0x2588
   __TEXT.__auth_stubs: 0x0
   __DATA_CONST.__const: 0xe00
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x10
   __DATA_CONST.__got: 0x0
-  __AUTH_CONST.__const: 0x4cd8
+  __AUTH_CONST.__const: 0x4d08
   __AUTH_CONST.__cfstring: 0x960
   __AUTH_CONST.__weak_auth_got: 0x18
   __AUTH_CONST.__auth_got: 0x0

   - /usr/lib/libTelephonyUtilDynamic.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1873
-  Symbols:   3075
-  CStrings:  1475
+  Functions: 1878
+  Symbols:   3082
+  CStrings:  1497
 
Symbols:
+ GCC_except_table109
+ GCC_except_table124
+ GCC_except_table144
+ GCC_except_table175
+ GCC_except_table236
+ GCC_except_table254
+ GCC_except_table258
+ GCC_except_table262
+ GCC_except_table263
+ GCC_except_table268
+ GCC_except_table274
+ GCC_except_table275
+ GCC_except_table363
+ GCC_except_table79
+ GCC_except_table94
+ GCC_except_table96
+ _TelephonyUtilIsOversteerEnabled
+ __Z8asString18RegistrationStatus
+ __ZN2sd23RCSSubscriberController25qualifiedToProceedChangedEb
+ __ZN2sd27IMSSubscriberControllerBase25qualifiedToProceedChangedEb
+ __ZNK2sd18IMSSubscriberModel33notifyQualifiedToProceedIfChangedEb
+ __ZThn56_N2sd23RCSSubscriberController25qualifiedToProceedChangedEb
+ __ZThn56_N2sd27IMSSubscriberControllerBase25qualifiedToProceedChangedEb
+ __os_log_debug_impl
- GCC_except_table132
- GCC_except_table141
- GCC_except_table145
- GCC_except_table172
- GCC_except_table174
- GCC_except_table189
- GCC_except_table207
- GCC_except_table234
- GCC_except_table252
- GCC_except_table256
- GCC_except_table261
- GCC_except_table264
- GCC_except_table272
- GCC_except_table273
- GCC_except_table278
- GCC_except_table357
- GCC_except_table361
CStrings:
+ "/^sdk/usr/include/c++/v1/__vector/vector.h:414: libc++ Hardening assertion __n < size() failed: vector[] index out of bounds\n"
+ "/^sdk/usr/include/c++/v1/__vector/vector.h:419: libc++ Hardening assertion __n < size() failed: vector[] index out of bounds\n"
+ "/^sdk/usr/include/c++/v1/__vector/vector.h:434: libc++ Hardening assertion !empty() failed: front() called on an empty vector\n"
+ "/^sdk/usr/include/c++/v1/__vector/vector.h:442: libc++ Hardening assertion !empty() failed: back() called on an empty vector\n"
+ "/^sdk/usr/include/c++/v1/optional:1121: libc++ Hardening assertion this->has_value() failed: optional operator-> called on a disengaged value\n"
+ "/^sdk/usr/include/c++/v1/string:1497: libc++ Hardening assertion !empty() failed: string::front(): string is empty\n"
+ "/^sdk/usr/include/c++/v1/string_view:343: libc++ Hardening assertion (__end - __begin) >= 0 failed: std::string_view::string_view(iterator, sentinel) received invalid range\n"
+ "Cellular footprint is not required for VoWiFi, ok to bring up IMS PDN"
+ "Current DataContext is: %s. Checking CB key is not needed"
+ "DCN already scheduled"
+ "DomesticRoamingUpdate: roaming state %{bool}d"
+ "EmergencyAccessNetworkInfoUpdate: Not in emergency call. Don't send emergency access network info update"
+ "ISIM info didn't change"
+ "ImsPdpActive: Lazuli mode. Country Of Origination not required"
+ "ImsPdpActive: Not in iWLAN mode. Country Of Origination not required"
+ "Not submitting RCSServiceDuration metric for zero duration"
+ "Received PushURL: %{public}s"
+ "Returning isCellularFootprintSeen as %{bool}d"
+ "Roaming result remains as %s"
+ "RoamingUpdate: Ignore undetermined roaming state %s"
+ "Setting isCellularFootprintSeen to %{bool}d"
+ "Skipping fLastRegisteredNetworkInfo update: no valid cell info (RAT=%s DataMode=%s regStatus=%s)"
+ "Stored PushURL: %{public}s"
+ "Telephony was NOT %s successfully"
+ "Updating RCSPcscfPropertyList: \n"
+ "WiFiCalling-only mode: true. Baseband booted assertion required. iSimInfoReady: %{bool}d, deviceInfoReady: %{bool}d. BB booted assertion held: %{bool}d"
+ "addr = %s"
+ "fInCallImsPref is inactive!"
+ "handleCountryOfOrigination: mcc INT is: %u"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/include/c++/v1/__vector/vector.h:414: libc++ Hardening assertion __n < size() failed: vector[] index out of bounds\n"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/include/c++/v1/__vector/vector.h:419: libc++ Hardening assertion __n < size() failed: vector[] index out of bounds\n"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/include/c++/v1/__vector/vector.h:434: libc++ Hardening assertion !empty() failed: front() called on an empty vector\n"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/include/c++/v1/__vector/vector.h:442: libc++ Hardening assertion !empty() failed: back() called on an empty vector\n"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/include/c++/v1/optional:1121: libc++ Hardening assertion this->has_value() failed: optional operator-> called on a disengaged value\n"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/include/c++/v1/string:1497: libc++ Hardening assertion !empty() failed: string::front(): string is empty\n"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/include/c++/v1/string_view:343: libc++ Hardening assertion (__end - __begin) >= 0 failed: std::string_view::string_view(iterator, sentinel) received invalid range\n"
```
