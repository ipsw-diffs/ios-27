## locationd

> `/usr/libexec/locationd`

### Sections with Same Size but Changed Content

- `__TEXT.__init_offsets`
- `__TEXT.__gcc_except_tab`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_proto`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__auth_got`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__data`

```diff

-3188.0.11.0.2
-  __TEXT.__text: 0x1b618e4
+3190.0.4.0.0
+  __TEXT.__text: 0x1b63254
   __TEXT.__auth_stubs: 0x6960
-  __TEXT.__objc_stubs: 0x3f8e0
+  __TEXT.__objc_stubs: 0x3f9e0
   __TEXT.__init_offsets: 0xc24
-  __TEXT.__objc_methlist: 0x2f038
-  __TEXT.__const: 0x1672b8
+  __TEXT.__objc_methlist: 0x2f0a8
+  __TEXT.__const: 0x167388
   __TEXT.__gcc_except_tab: 0xdbabc
-  __TEXT.__oslogstring: 0x29a116
-  __TEXT.__cstring: 0x215139
-  __TEXT.__objc_methname: 0x5ecaf
-  __TEXT.__objc_classname: 0x81a2
-  __TEXT.__objc_methtype: 0x39f6e
+  __TEXT.__oslogstring: 0x29a4d6
+  __TEXT.__cstring: 0x215149
+  __TEXT.__objc_methname: 0x5ed8f
+  __TEXT.__objc_classname: 0x81c2
+  __TEXT.__objc_methtype: 0x39fbe
   __TEXT.__dlopen_cstrs: 0x4a
   __TEXT.__ustring: 0xa5e
   __TEXT.__constg_swiftt: 0x66c

   __TEXT.__swift5_proto: 0x50
   __TEXT.__swift5_assocty: 0x30
   __TEXT.__swift5_mpenum: 0x8
-  __TEXT.__unwind_info: 0x78730
+  __TEXT.__unwind_info: 0x78760
   __TEXT.__eh_frame: 0x1078
-  __DATA_CONST.__const: 0xc3228
-  __DATA_CONST.__cfstring: 0x45d20
-  __DATA_CONST.__objc_classlist: 0x14f0
+  __DATA_CONST.__const: 0xc32d8
+  __DATA_CONST.__cfstring: 0x460a0
+  __DATA_CONST.__objc_classlist: 0x14f8
   __DATA_CONST.__objc_catlist: 0xc8
   __DATA_CONST.__objc_protolist: 0xe60
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0xae0
-  __DATA_CONST.__objc_superrefs: 0x1330
-  __DATA_CONST.__objc_arraydata: 0x1c68
+  __DATA_CONST.__objc_superrefs: 0x1338
+  __DATA_CONST.__objc_arraydata: 0x1c78
   __DATA_CONST.__objc_dictobj: 0xb18
   __DATA_CONST.__objc_intobj: 0x2e98
   __DATA_CONST.__objc_doubleobj: 0x160

   __DATA_CONST.__auth_got: 0x34d0
   __DATA_CONST.__got: 0x26e0
   __DATA_CONST.__auth_ptr: 0x720
-  __DATA.__objc_const: 0x50788
-  __DATA.__objc_selrefs: 0x14120
-  __DATA.__objc_ivar: 0x3d0c
-  __DATA.__objc_data: 0xd790
+  __DATA.__objc_const: 0x508f0
+  __DATA.__objc_selrefs: 0x14158
+  __DATA.__objc_ivar: 0x3d28
+  __DATA.__objc_data: 0xd7e0
   __DATA.__data: 0x63178
   __DATA.__common: 0x221c0
   __DATA.__bss: 0x13218

   - /usr/lib/swift/libswift_Concurrency.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 115039
+  Functions: 115055
   Symbols:   3017
-  CStrings:  86311
+  CStrings:  86357
 
CStrings:
+ "/^sdk/usr/local/include/boost/geometry/algorithms/detail/throw_on_empty_input.hpp"
+ "/^sdk/usr/local/include/boost/uuid/string_generator.hpp"
+ "/^sdk/usr/local/include/google/protobuf/repeated_field.h"
+ "/^sdk/usr/local/include/google/protobuf/wire_format_lite_inl.h"
+ "19:13:34"
+ "19:22:40"
+ "@\"CLBackgroundIndicatorSessionTracker\""
+ "@36@0:8i16@20i28B32"
+ "@48@0:8i16@20@28@36B44"
+ "Aggregated Igneous classifier statistics, info,%{public}u,delta,%u,%u,%u,%u,pending,%d,%d,%d,%d"
+ "CLBackgroundIndicatorSessionTracker"
+ "Dec 11 2026"
+ "Dec 11 2026 19:18:12"
+ "Ignoring Igneous classifier reply without the present bit, %{public}u"
+ "PressureDisturbance analytics blocked by IHA disabled."
+ "PressureDisturbanceAnalytics"
+ "Sending Igneous classifier statistics, v,%d, m,%d, h,%d, f,%d, info,%{public}d, intervalMinutes,%d, timeTrusted,%d"
+ "Sending analytics PressureDisturbance,pressureMax,%.0f,pressureMin,%.0f,pressureMean,%.0f,pressureRange,%.1f,pressureStd,%.1f,zeta,%.3f,correlation,%.3f,windowLength,%u,timeHeaterOn,%u,tau,%u,motionType,0x%x,isWet,%d"
+ "_backgroundDuration"
+ "_backgroundStretchStartTime"
+ "_foregroundTransitions"
+ "_indicatorFirstShownTime"
+ "_longestBackgroundStretch"
+ "_sessionTracker"
+ "_visibleIntervalStartTime"
+ "backgroundDuration"
+ "beginBackgroundStretchAt:"
+ "classifierEnforce"
+ "classifierIntervalMinutes"
+ "classifierModelId"
+ "com.apple.Maps.MapsIntents"
+ "com.apple.Motion.PressureDisturbance"
+ "com.apple.locationd.backgroundindicator.session"
+ "endBackgroundStretchAt:"
+ "endReason"
+ "endSession:"
+ "endSessionAt:reason:"
+ "endedInForeground"
+ "foregroundTransitions"
+ "indicatorBecameVisibleAt:"
+ "indicatorStoppedBeingVisibleAt:"
+ "initWithPid:clientKey:source:backgrounded:"
+ "initWithPid:name:clientKey:queue:backgrounded:"
+ "isWet"
+ "longestBackgroundStretch"
+ "numClassifierFailOpen"
+ "numClassifierKeepHighScore"
+ "numClassifierKeepMidScore"
+ "numClassifierVeto"
+ "pressureMax"
+ "pressureMean"
+ "pressureMin"
+ "pressureRange"
+ "pressureStd"
+ "setIndicatorEnabled:"
+ "tau"
+ "timeHeaterOn"
+ "v28@0:8Q16i24"
+ "virtual void CLMotionCoprocessor::visitPressureDisturbanceAnalytics(const CMMotionCoprocessorReply::PressureDisturbanceAnalytics *)"
+ "void CLKappaNotifier::aggregateIgneousClassifierStatistics(const CMMotionCoprocessorReply::SafetyIgneousClassifier &)"
+ "windowLength"
+ "zeta"
+ "{\"msg%{public}.0s\":\"#visibility Background indicator session ended\", \"Client\":%{public, location:escape_only}@, \"Pid\":%{public}d, \"Source\":%{public}d, \"SessionDuration\":\"%{public}f\", \"BackgroundDuration\":\"%{public}f\", \"LongestBackgroundStretch\":\"%{public}f\", \"ForegroundTransitions\":%{public}d, \"EndReason\":%{public, location:VisibilityAssertionInvalidationReason}lld, \"EndedInForeground\":%{public}hhd}"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/boost/geometry/algorithms/detail/throw_on_empty_input.hpp"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/boost/uuid/string_generator.hpp"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/google/protobuf/repeated_field.h"
- "/AppleInternal/Library/BuildRoots/<BUILDROOT>/Applications/Xcode.app/Contents/Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS27.3.Internal.sdk/usr/local/include/google/protobuf/wire_format_lite_inl.h"
- "21:29:34"
- "21:37:59"
- "@44@0:8i16@20@28B36i40"
- "Nov 17 2026"
- "Nov 17 2026 21:33:42"
- "TB,R,N,GisMetricValid,V_metricValid"
- "_everBackgrounded"
- "_metricValid"
- "_registration"
- "_startedInBackground"
- "initWithPid:name:queue:backgrounded:registration:"
- "isMetricValid"
- "metricValid"
```
