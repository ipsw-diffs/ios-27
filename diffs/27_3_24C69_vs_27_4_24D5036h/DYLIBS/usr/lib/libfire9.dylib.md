## libfire9.dylib

> `/usr/lib/libfire9.dylib`

```diff

-36.0.2.0.0
-  __TEXT.__text: 0x302b5c
+38.0.1.0.0
+  __TEXT.__text: 0x302c14
   __TEXT.__const: 0x555a8
-  __TEXT.__cstring: 0x1bbc1
-  __TEXT.__oslogstring: 0x194c2
+  __TEXT.__cstring: 0x1bbae
+  __TEXT.__oslogstring: 0x1957e
   __TEXT.__auth_stubs: 0x0
   __DATA_CONST.__const: 0xa960
   __DATA_CONST.__got: 0x0

   - /usr/lib/libc++.1.dylib
   Functions: 7611
   Symbols:   8827
-  CStrings:  5180
+  CStrings:  5181
 
Symbols:
+ __ZN7BlueFin10GlDineCtrl23ChipData_GRABSNQ_679078EPvs
+ __ZN7BlueFin11GlDbgEngine23ChipData_GRABSNQ_679078EPvs
+ __ZN7BlueFin13GlPeMeIfDummy23ChipData_GRABSNQ_679078EPvs
+ __ZN7BlueFin15GlEngineImplStd23ChipData_GRABSNQ_679078EPvs
+ __ZN7BlueFin18GlComStressTestMgr23ChipData_GRABSNQ_679078EPvs
+ __ZN7BlueFin9GlDbgMeIf23ChipData_GRABSNQ_679078EPvs
+ ___func__._ZN7BlueFin15GlEngineImplStd23ChipData_GRABSNQ_679078EPvs
- __ZN7BlueFin10GlDineCtrl23ChipData_GRABSNQ_678505EPvs
- __ZN7BlueFin11GlDbgEngine23ChipData_GRABSNQ_678505EPvs
- __ZN7BlueFin13GlPeMeIfDummy23ChipData_GRABSNQ_678505EPvs
- __ZN7BlueFin15GlEngineImplStd23ChipData_GRABSNQ_678505EPvs
- __ZN7BlueFin18GlComStressTestMgr23ChipData_GRABSNQ_678505EPvs
- __ZN7BlueFin9GlDbgMeIf23ChipData_GRABSNQ_678505EPvs
- ___func__._ZN7BlueFin15GlEngineImplStd23ChipData_GRABSNQ_678505EPvs
Functions:
~ __ZN7BlueFin16GlMeSrdAidingMgr18FormatAidingForEswEPNS_17aiding_param_typeERKNS_10GlMeAcqWinEbdRKNS_10GlSignalIdE : 2900 -> 2976
~ __ZN7BlueFin19GlMeSrdEstCrossCorr3RunERKNS_16GlMeSrdPhysConstERKNS_17GlMeAllSrchParamsERKNS_17GlMeEswSrchParamsERKNS_17GlMeSrdCNoResultsERKNS_24GlMeSrdAsicAltPkSrchMsmtERNS_23GlMeSrdCrossCorrResultsE : 1228 -> 1236
~ __ZN7BlueFin13GlMeSrdEstCNo3RunERKNS_16GlMeSrdPhysConstERKNS_17GlMeAllSrchParamsERKNS_17GlMeEswSrchParamsERKNS_21GlMeHostCNoSrchParamsERKNS_10GlSignalIdERKNS_22GlMeSrdAsicCNoSrchMsmtEfRNS_17GlMeSrdCNoResultsE : 1564 -> 1656
~ __ZN7BlueFin16GlMeSrdSatReport26RunSrchEstimatorAlgorithmsERKNS_17GlMeAllSrchParamsERKNS_25GlMeHostCodePrmSrchParamsERKNS_17GlMeEswSrchParamsEfRKNS_25GlMeSrdSatRptSearchMsmtMIERNS_24GlMeSrdAcqWindowMsmtInfoE : 3184 -> 3120
~ __ZN7BlueFin25GlMeSrdSatRptSearchMsmtMIC2ERKNS_22GlMeSrdSatRptRpcBufferERKNS_10GlSignalIdERKNS_25GlMeReceiverParametersIfcERKNS_20GlMeSrdAsicConfigIfcEj : 4988 -> 5060
CStrings:
+ "@(#)Broadcom GLL ver. 172.20.28 679078, 2026/Nov/01, 14:15:21, build_job_id:__BUILDJOBID__, %s://depot/client/core/rel/Olympic/OSX_20.28.658483.v9.0/...\n"
+ "BuildAltPkMsmt: MagSum %u smaller than peak sum %u; invalidating alternate peaks\n"
+ "ChipData_GRABSNQ_679078"
+ "Dec  2 2026, 02:21:28"
+ "FIRE@38.0.1 GLL@679078"
+ "SrchEstCNo: ulTotalMagSum %u smaller than ulSumVec %u; estimating ulTotalMagSum from average Cvec height\n"
- "@(#)Broadcom GLL ver. 172.20.28 678505, 2026/Oct/25, 16:45:51, build_job_id:__BUILDJOBID__, %s://depot/client/core/rel/Olympic/OSX_20.28.658483.v9.0/...\n"
- "ChipData_GRABSNQ_678505"
- "FIRE@36.0.2 GLL@678505"
- "FormatAidingForEsw"
- "Nov 14 2026, 17:03:08"
```
