## anomalydetectiond

> `/usr/libexec/anomalydetectiond`

### Sections with Same Size but Changed Content

- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_dictobj`

```diff

-175.0.7.0.0
-  __TEXT.__text: 0x38e844
-  __TEXT.__auth_stubs: 0x19e0
-  __TEXT.__objc_stubs: 0xb320
-  __TEXT.__objc_methlist: 0x9770
-  __TEXT.__const: 0x10146
-  __TEXT.__gcc_except_tab: 0x12b30
-  __TEXT.__cstring: 0x1d451
-  __TEXT.__oslogstring: 0x14143
-  __TEXT.__objc_classname: 0x113f
-  __TEXT.__objc_methtype: 0x6843
-  __TEXT.__objc_methname: 0xe5e9
+175.0.9.0.0
+  __TEXT.__text: 0x3a8540
+  __TEXT.__auth_stubs: 0x1ae0
+  __TEXT.__objc_stubs: 0xb4a0
+  __TEXT.__objc_methlist: 0x97f8
+  __TEXT.__const: 0x13f56
+  __TEXT.__gcc_except_tab: 0x13368
+  __TEXT.__cstring: 0x1eafc
+  __TEXT.__oslogstring: 0x14ff9
+  __TEXT.__objc_classname: 0x115c
+  __TEXT.__objc_methtype: 0x686a
+  __TEXT.__objc_methname: 0xe79f
   __TEXT.__ustring: 0x10ae
-  __TEXT.__unwind_info: 0xd220
-  __TEXT.__eh_frame: 0x670
-  __DATA_CONST.__const: 0x29738
-  __DATA_CONST.__cfstring: 0x74a0
-  __DATA_CONST.__objc_classlist: 0x510
+  __TEXT.__unwind_info: 0xd990
+  __TEXT.__eh_frame: 0x6b0
+  __DATA_CONST.__const: 0x29b80
+  __DATA_CONST.__cfstring: 0x7a60
+  __DATA_CONST.__objc_classlist: 0x518
   __DATA_CONST.__objc_catlist: 0x8
   __DATA_CONST.__objc_protolist: 0x130
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x470
   __DATA_CONST.__objc_intobj: 0x1ad0
-  __DATA_CONST.__objc_arraydata: 0x240
-  __DATA_CONST.__objc_arrayobj: 0x30
+  __DATA_CONST.__objc_arraydata: 0x2d0
+  __DATA_CONST.__objc_arrayobj: 0xd8
   __DATA_CONST.__objc_dictobj: 0x320
   __DATA_CONST.__objc_doubleobj: 0x10
-  __DATA_CONST.__auth_got: 0xd08
-  __DATA_CONST.__got: 0x730
-  __DATA_CONST.__auth_ptr: 0x50
-  __DATA.__objc_const: 0x11b18
-  __DATA.__objc_selrefs: 0x38e8
-  __DATA.__objc_ivar: 0xa78
-  __DATA.__objc_data: 0x32a0
-  __DATA.__data: 0x20a0
-  __DATA.__bss: 0x240
-  __DATA.__common: 0x8
+  __DATA_CONST.__auth_got: 0xd88
+  __DATA_CONST.__got: 0x740
+  __DATA_CONST.__auth_ptr: 0x58
+  __DATA.__objc_const: 0x11c18
+  __DATA.__objc_selrefs: 0x3958
+  __DATA.__objc_ivar: 0xa80
+  __DATA.__objc_data: 0x32f0
+  __DATA.__data: 0x20a8
+  __DATA.__bss: 0x390
+  __DATA.__common: 0x10
   - /System/Library/Frameworks/CoreFoundation.framework/CoreFoundation
   - /System/Library/Frameworks/CoreLocation.framework/CoreLocation
   - /System/Library/Frameworks/CoreServices.framework/CoreServices

   - /usr/lib/libcompression.dylib
   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 17655
-  Symbols:   653
-  CStrings:  10057
+  Functions: 18086
+  Symbols:   672
+  CStrings:  10310
 
Symbols:
+ _CFNumberGetTypeID
+ _CFNumberGetValue
+ _CFNumberIsFloatType
+ _CFPreferencesAppSynchronize
+ _CFPreferencesCopyAppValue
+ _MGGetSInt32Answer
+ _OBJC_CLASS_$_UNNotificationSound
+ __ZSt7nothrow
+ __ZnwmRKSt9nothrow_t
+ __os_log_debug_impl
+ _arc4random_uniform
+ _hypot
+ _kCFPreferencesCurrentApplication
+ _log
+ _log10
+ _malloc_type_calloc
+ _memset_pattern16
+ _snprintf
+ _vsnprintf
CStrings:
+ " (%.0f ms)"
+ " cause=%s armed=%d quiet=%u histS=%s maxVar_mg2=%u candDt_ms=%s exitDt_ms=%s nearFireDt_ms=%s firesTotal=%u last=%s episodes=%u"
+ " fireP=%s"
+ " retryIn=%lld"
+ " sample=%s draw=%s/%u day=%u/%u"
+ " since_T_ms=%s since_onset_ms=%s"
+ "%.1f"
+ "%.6f"
+ "%@\n%@"
+ "%@ %.0f ms"
+ "%g"
+ "%u.%u"
+ "%{public}s"
+ "(key hidden in this build)"
+ "(no answer)"
+ "(not a boolean)"
+ "(not a number)"
+ "-"
+ "2"
+ "?"
+ "@"
+ "AOP to AP"
+ "AOP2Unknown"
+ "Added Igneous notification %{public}@"
+ "AllowedHostTest"
+ "B24@0:8B16B20"
+ "BuildVersion"
+ "CMVector3d CMIgneousCausalSample::accelMg() const"
+ "CPU"
+ "CS IgneousAOP1Upload %s: s=%u id=%s outcome=%u/%s cause=%s policy=%s cap=%s daily=%u/%u hourly=%u/%u why=%s%s%s"
+ "CS IgneousAOP1Upload %s: s=%u realtimePayloadUploaded=%u reason=%s charge=%s daily=%u/%u hourly=%u/%u%s"
+ "CS IgneousAOP1Upload %s: the configured %s cap means nothing as it is (range 0..%u), using %u. configured=%s"
+ "CS IgneousAOP1Upload caps: s=%u daily=%u(%s) hourly=%u(%s) dailyResetIn_h=%s"
+ "CS IgneousAOP1Upload clock-moved-back: charges in the future of now were clamped to now. clamped=%u"
+ "CS IgneousAOP1Upload duplicate: s=%u the trigger time was uploaded already, no payload, no token, no engine"
+ "CS IgneousAOP1Upload hold-grace: s=%u T=%llu still waiting after %.1f s, fail-open after %.1f s more"
+ "CS IgneousAOP1Upload hold: s=%u waiting for the engine verdict, fail-open after %.1f s"
+ "CS IgneousAOP1Upload no-payload: s=%u reason=%s"
+ "CS IgneousAOP1Upload read-back: no payload, the engine will not serve it (%{public}s), T=%llu"
+ "CS IgneousAOP1Upload read-back: no trigger time, no payload, no engine, no token"
+ "CS IgneousAOP1Upload read-back: payload without sendAPWakeTimestampMctUs, T=%llu"
+ "CS IgneousAOP1Upload repeat: s=%u the trigger time is held or decided already, no payload, no token"
+ "CS IgneousAOP1Upload save-failed: the charge could not be stored, it may be lost on a restart. charges=%u"
+ "CS IgneousAOP1Upload saved: ms=%.2f"
+ "CS IgneousAOP1Upload state-unreadable: the stored charges are unreadable or partly junk, the readable ones are used"
+ "CS IgneousAP breaker TRIPPED: the last process ended with the engine alive on build %{public}@ (trip number %u). The engine is off for 24 h, until %{public}@. Triggers and uploads are not affected. Boot ids known: marker %{public}s, now %{public}s."
+ "CS IgneousAP breaker-restart: the last process ended with the engine alive on build %{public}@, but the device has restarted since (boot id changed): not counted as a crash of the engine, the engine runs"
+ "CS IgneousAP breaker: engine off, %.1f h left, back at %{public}@ (trip number %u). Triggers and uploads are not affected."
+ "CS IgneousAP breaker: the 24 h are over, the engine is armed again (trips so far %u)"
+ "CS IgneousAP breaker: the boot session id can not be read (errno %d): a leftover marker is taken for a crash, also after a restart of the device"
+ "CS IgneousAP breaker: the breaker state was not flushed (CFPreferencesAppSynchronize failed)"
+ "CS IgneousAP breaker: the clock was set back before the trip time, the engine is armed again (trips so far %u)"
+ "CS IgneousAP breaker: the marker was not flushed (CFPreferencesAppSynchronize failed), no engine this session"
+ "CS IgneousAP breaker: the removal of the marker was not flushed to disk (CFPreferencesAppSynchronize failed)"
+ "CS IgneousAP breaker: the trip belongs to another OS build, the engine is armed on build %{public}@ (trips so far %u)"
+ "CS IgneousAP create: s=%u created=1 mode=%s extDm=%d build=%s"
+ "CS IgneousAP declined: s=%u reason=%s"
+ "CS IgneousAP disabled: s=%u"
+ "CS IgneousAP end: s=%u reason=%s engine=none pendingLost=%u"
+ "CS IgneousAP end: s=%u reason=%s requests=%u/%u pendingLost=%u accel=%u/%u/%u dm=%u/%u/%u/%u/%u joined=%u/%u/%u/%u fires=%u startsRefused=%u earlyViol=%u leadDmUs=%u leadAccelUs=%u wallCallUs=%u wallTickUs=%u tickCpuUs=%u cpuFirstUs=%llu cpuLaterMaxUs=%llu cpuTotalUs=%llu cpuClockBad=%u/%u wallFirstUs=%llu wallLaterMaxUs=%llu wallTotalUs=%llu disabled=%d selfCheck=%d dataThroughDT_ms=%s cpuClockFrozen=%s"
+ "CS IgneousAP fire: s=%u C=%llu T2=%llu cusum=%llu doneAt=%llu outcome=%u/%s p=%s fpv=%u md=%u anchor=%u"
+ "CS IgneousAP gate: s=%u created=%d DeviceClassNumber=%s DeviceSupportsAOP2=%s build=%s"
+ "CS IgneousAP kappa-conversion: the deferred preferences flush failed (CFPreferencesAppSynchronize)"
+ "CS IgneousAP mode-unsupported: the value of the mode key means nothing, mode=off source=%{public}s"
+ "CS IgneousAP mode: set by the config asset, mode=%{public}s"
+ "CS IgneousAP not-requested: s=%u T=%llu reason=%s"
+ "CS IgneousAP pending-dropped: s=%u T=%llu"
+ "CS IgneousAP request-refused: s=%u T=%llu"
+ "CS IgneousAP request: s=%u id=%u T=%llu via=%s age_ms=%lld"
+ "CS IgneousAP result: s=%u id=%u via=%s T=%llu outcome=%u/%s flags=0x%x p=%s keep5=%d keep1=%d miss=%u fires=%u t2_dT_ms=%s dec_dT_ms=%s data_dT_ms=%s fpv=%u/%u/%u md=%u/%u/%u anchor=%u onset_q=%u onset_dT_ms=%s"
+ "CSIgneousAOP1LastTriggerTimestamp"
+ "CSIgneousAOP1SampleMaxPerDay"
+ "CSIgneousAOP1SampleNoDetectionOneIn"
+ "CSIgneousAOP1SampleVetoOneIn"
+ "CSIgneousAOP1UploadCapPerDay"
+ "CSIgneousAOP1UploadCapPerHour"
+ "CSIgneousAOP1UploadCharges"
+ "CSIgneousAPEngineActive"
+ "CSIgneousAPEngineActiveBoot"
+ "CSIgneousAPEngineMode"
+ "CSIgneousAPEngineTripBuild"
+ "CSIgneousAPEngineTripCount"
+ "CSIgneousAPEngineTripTime"
+ "CSIgneousHeldRealtimePayload"
+ "CSIgneousRealtimeUploadNotification"
+ "CandidateTooLate"
+ "ClassUnknown"
+ "DeviceClassNumber"
+ "DeviceSupportsAOP2"
+ "Disabled"
+ "ERROR,Die,Time,%.3f,Function,\"%s\",CMIgneousCausalSample::accelMg() needs hasGround and hasAttitude\n"
+ "ERROR,Die,Time,%.3f,Function,\"%s\",CMIgneousFeatureExtractor numSnapshotOffsets %zu > %zu\n"
+ "ERROR,Die,Time,%.3f,Function,\"%s\",CMIgneousFeatureVector feature index %zu out of range\n"
+ "ERROR,Die,Time,%.3f,Function,\"%s\",CMIgneousFpVetoFeatures reset() keeps the constructed dt\n"
+ "ERROR,Die,Time,%.3f,Function,\"%s\",reset() keeps the constructed dt\n"
+ "Failed to add Igneous notification %{public}@,error,%@"
+ "Flushed"
+ "HasAOP2"
+ "HistoryShort"
+ "Igneous real-time upload not allowed, spooling instead, configured %{public}@, country %{private}@"
+ "Igneous realtime upload notification not posted: unknown result %ld"
+ "ImpulseDecay"
+ "ImpulseDutyCycle"
+ "InputGap"
+ "InsufficientExcitation"
+ "Keep"
+ "ModelFailed"
+ "MotionSubsided"
+ "No stage latency"
+ "NoDetection"
+ "None"
+ "Not uploaded: Improve Safety is off. Saved for retry"
+ "Not uploaded: certificate rejected. Saved for retry"
+ "Not uploaded: network error. Saved for retry"
+ "Not uploaded: no certificate. Saved for retry"
+ "Not uploaded: no usable network. Saved for retry"
+ "Not uploaded: payload dropped"
+ "Not uploaded: signing failed. Saved for retry"
+ "Not uploaded: uploader stopped"
+ "NotArmed"
+ "NotIOSDevice"
+ "NotIPhone"
+ "NotScored"
+ "Onset to trigger"
+ "Payload creation"
+ "Payload lost: save failed"
+ "Signing"
+ "SlotBusy"
+ "T@,&,N,V_stats"
+ "T@?,C,N,V_send"
+ "TimedOut"
+ "TooQuiet"
+ "Upload"
+ "Uploaded"
+ "UserHandling"
+ "Veto"
+ "[IgneousAPEngine] classifier model self-check failed on vector %zu: status %u, pQuake %f (expected %f +- %f), keep5 %d (expected %d), keep1 %d (expected %d); Keep / Veto verdicts are now reported as ModelFailed"
+ "[IgneousAPEngine] classifier model self-check failed: no known-answer vectors; Keep / Veto verdicts are now reported as ModelFailed"
+ "[IgneousAPEngine] early-rule violation: AP detector fire T2 %llu inside an early decision's window (end %llu)"
+ "[IgneousAPEngine] not created: %{public}s (apiVersion %u, this library %u)"
+ "[IgneousAPEngine] not created: platform %{public}s (verdict %u), deviceClass %d, supportsAOP2 %d"
+ "[IgneousAPEngine] not created: the allocation of %zu bytes failed"
+ "[IgneousAPEngine] self-disabled: tick %u took %llu us of %{public}s time (budget %llu us), %u in a row"
+ "[IgneousAPEngine] the thread CPU clock does not advance (0 ns of CPU in %llu ms of calls): the self-disable now judges ticks by wall time (budget %llu us, first data tick %llu us, %u in a row)"
+ "[IgneousAPEngine] tick %u over budget: %llu us of %{public}s time (budget %llu us), %llu us of wall time; %u in a row disable the engine"
+ "[IgneousAPEngine] warning: onset %llu after the AOP1 trigger %llu by %llu us (AP detector fire candidate %llu, T2 %llu, anchor source %u); onset dropped"
+ "_send"
+ "_stats"
+ "asset"
+ "bool CMIgneousFeatureExtractor::start(const Config &, const CMIgneousSampleSource &, double, double, size_t, CMIgneousFeatureScratch &)"
+ "bool CMIgneousFeatures_Types::CMIgneousFeatureVector<double, 32>::isValid(size_t) const [T = double, N = 32]"
+ "bool CMIgneousFeatures_Types::CMIgneousFeatureVector<float, 25>::isValid(size_t) const [T = float, N = 25]"
+ "breaker"
+ "bypass"
+ "cap-clamped"
+ "cap-ignored"
+ "cap-refused"
+ "charges"
+ "com.apple.Igneous.RealtimeUpload."
+ "com.apple.Igneous.RealtimeUploadCategory"
+ "config of another API version"
+ "country-unknown"
+ "create-null"
+ "dayStart"
+ "declined"
+ "defaultSound"
+ "disabled"
+ "duplicate"
+ "engine-breaker-tripped"
+ "engine-end"
+ "engine-mode-off"
+ "engine-not-compiled-in"
+ "engine-not-serving"
+ "engine-serving"
+ "first-cycle"
+ "flushed"
+ "kappa-conversion"
+ "keep"
+ "kern.bootsessionuuid"
+ "limit"
+ "live"
+ "mode-off"
+ "modelfailed"
+ "na"
+ "no config"
+ "no-hold"
+ "no-payload-attempted"
+ "no-verdict"
+ "nodetection"
+ "none"
+ "not-authorized"
+ "not-newer"
+ "not-requested"
+ "not-served"
+ "not-supported"
+ "notifyRealtimeUpload:"
+ "notscored"
+ "objCType"
+ "observed"
+ "off"
+ "ok"
+ "payload-lost"
+ "pending-dropped"
+ "perDay"
+ "perHour"
+ "postNotificationWithTitle:body:identifier:"
+ "processIgneousRealtimePayload:identifier:apTriggerTime:apTriggerMctUs:realtimeAllowed:stats:"
+ "real-time upload not allowed"
+ "realtimeUploadNotificationContentForEvent:"
+ "recording-cap-refused"
+ "recording-dropped"
+ "recording-kept"
+ "refuse"
+ "refused"
+ "registerNotificationCategoriesOnCenter:"
+ "repeat"
+ "request"
+ "request-refused"
+ "sampleStart"
+ "send"
+ "session-end"
+ "setSend:"
+ "setShouldPreventNotificationDismissalAfterDefaultAction:"
+ "setSound:"
+ "setStats:"
+ "shadow"
+ "shouldNotifyRealtimeUploadOnInternalInstall:defaultEnabled:"
+ "slotbusy"
+ "stale"
+ "stats"
+ "stringWithString:"
+ "table-full"
+ "tick"
+ "timedout"
+ "timeout"
+ "unknown verdict"
+ "upload-failopen"
+ "upload-not-allowed"
+ "uploadRealtimePayload:identifier:realtimeAllowed:stats:"
+ "uploaded"
+ "v44@0:8@16@24B32@36"
+ "v60@0:8@16@24d32Q40B48@52"
+ "verdict"
+ "veto"
+ "void CMIgneousFeatures_Types::CMIgneousFeatureVector<double, 32>::clear(size_t) [T = double, N = 32]"
+ "void CMIgneousFeatures_Types::CMIgneousFeatureVector<float, 25>::clear(size_t) [T = float, N = 25]"
+ "void CMIgneousFeatures_Types::CMIgneousFeatureVector<float, 25>::set(size_t, T) [T = float, N = 25]"
+ "void CMIgneousFpVetoFeatures::reset(const Config &)"
+ "void CMIgneousMetadataFeatures::reset(const Config &)"
+ "wall"
+ "withheld"
+ "withheld-sampled"
+ "withhold"
+ "would-upload"
+ "would-upload-failopen"
+ "would-withhold"
+ "zero-timestamp"
- "Igneous real-time payload not allowed, configured %{public}@, country %{private}@"
- "getSystemBuildVersion"
- "processIgneousRealtimePayload:identifier:apTriggerTime:apTriggerMctUs:stats:"
- "v56@0:8@16@24d32Q40@48"
```
