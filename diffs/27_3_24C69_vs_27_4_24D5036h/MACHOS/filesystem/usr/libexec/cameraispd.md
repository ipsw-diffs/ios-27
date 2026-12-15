## cameraispd

> `/usr/libexec/cameraispd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__got`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_const`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-20.207.0.0.0
-  __TEXT.__text: 0x7f0c0
-  __TEXT.__auth_stubs: 0x1fc0
+20.306.2.0.0
+  __TEXT.__text: 0x84550
+  __TEXT.__auth_stubs: 0x1ff0
   __TEXT.__objc_stubs: 0x11e0
   __TEXT.__objc_methlist: 0x270
-  __TEXT.__gcc_except_tab: 0x1a28
-  __TEXT.__const: 0x2c20
-  __TEXT.__cstring: 0x7e60
-  __TEXT.__oslogstring: 0x60bf
+  __TEXT.__gcc_except_tab: 0x1bb4
+  __TEXT.__const: 0x2c88
+  __TEXT.__cstring: 0x820b
+  __TEXT.__oslogstring: 0x62bc
   __TEXT.__objc_methname: 0x13f2
   __TEXT.__objc_classname: 0x88
   __TEXT.__objc_methtype: 0x10ca
-  __TEXT.__unwind_info: 0x12c8
-  __DATA_CONST.__const: 0x9aa0
-  __DATA_CONST.__cfstring: 0x3080
+  __TEXT.__unwind_info: 0x1360
+  __DATA_CONST.__const: 0x9b20
+  __DATA_CONST.__cfstring: 0x3100
   __DATA_CONST.__objc_classlist: 0x18
   __DATA_CONST.__objc_protolist: 0x18
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_intobj: 0x78
   __DATA_CONST.__objc_arraydata: 0x10
   __DATA_CONST.__objc_arrayobj: 0x30
-  __DATA_CONST.__auth_got: 0xff0
+  __DATA_CONST.__auth_got: 0x1008
   __DATA_CONST.__got: 0xce0
   __DATA_CONST.__auth_ptr: 0x48
   __DATA.__objc_const: 0x5c8

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libtailspin.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 1585
-  Symbols:   937
-  CStrings:  1937
+  Functions: 1626
+  Symbols:   940
+  CStrings:  1966
 
Symbols:
+ _dispatch_group_async
+ _dispatch_time
+ _localtime_r
CStrings:
+ "%s - DumpGmc: cannot open %s\n"
+ "%s - DumpGmc: dump directory does not fit in %zu bytes, not dumping this run\n"
+ "%s - GMC cache ready: projector version %d\n"
+ "%s - GMC post-ISF distortion center offset: %.9f, %.9f\n"
+ "%s - GMC: projector info refresh did not complete in %d msec\n"
+ "%s - GMC_RAW_RESULT ts=%s status=%d statusStr=\"%s\" rotAng=[%.9g %.9g %.9g] (mrad) EFL=%.9g (IR px) eflUm=%.9g dcRan=%d dcx=%.9g dcy=%.9g (IR px) dcApplied=%d dcoffx=%.9g dcoffy=%.9g (mm) dopDc=%.9g dopEfl=%.9g coverage=%.9g gmsPoints=%u durationMs=%d\n"
+ "%s%s-GMC-%u%s"
+ "%s: CloseInterfaceToSavageCam without a matching open\n"
+ ".bin"
+ ".out.bin"
+ "/var/mobile/Media/DCIM/"
+ "20.306.2"
+ "DcEstimateX"
+ "DcEstimateY"
+ "DopDc"
+ "DopEfl"
+ "DumpGmcDir"
+ "Error: GMC-DC offset is not finite."
+ "GMC Fail: DC fit still trimming after the last fit"
+ "GMC Fail: DC solve DOP_DC too large"
+ "GMC Fail: DC solve DOP_EFL too large"
+ "GMC Fail: DC solve failed"
+ "GMC Fail: Distortion center out of tolerance"
+ "GMC Fail: Not enough points after DC outlier rejection"
+ "GMC_DCDopTest, DOP_DC: %lf, DOP_EFL: %lf, thresholds: (%lf, %lf)\n"
+ "GMC_DCToleranceTest, offset: (%lf, %lf) mm, tolerance: %lf mm\n"
+ "GMC_DC_DIAG dcx=%.6f dcy=%.6f sigx=%.6f sigy=%.6f dopdc=%.6f dopefl=%.6f resid=%.6e n=%u status=%d\n"
+ "GMC_DC_OUTLIERS n=%u valid=%u kept=%u rejected=%u sigma_anchored=%.6f sigma_fit=%.6f fits=%u still_trimmed=%u status=%d lmeds_samples=%u anchored_rounds=%u\n"
+ "ISF: History does not contain enough active records (%d of %d < %d) to give a reliable result."
+ "ISF: New calculated distortion center: x=%.9f, y=%.9f"
+ "RefreshOnPowerThread"
+ "com.apple.gmc.refresh"
+ "gmcDumpWrite"
- "%s%d.bin"
- "/var/mobile/Media/DCIM/%s-GMC-"
- "20.207"
- "ISP still in use by another session; keeping shared interface open\n"
```
