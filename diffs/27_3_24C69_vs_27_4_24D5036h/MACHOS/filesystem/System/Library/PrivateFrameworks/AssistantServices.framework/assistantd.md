## assistantd

> `/System/Library/PrivateFrameworks/AssistantServices.framework/assistantd`

### Sections with Same Size but Changed Content

- `__TEXT.__eh_frame`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA.__data`

```diff

-3610.19.4.11.1
-  __TEXT.__text: 0x3b2010
+3615.1.3.0.0
+  __TEXT.__text: 0x3b39d8
   __TEXT.__auth_stubs: 0x3b10
-  __TEXT.__objc_stubs: 0x4c300
-  __TEXT.__objc_methlist: 0x25488
+  __TEXT.__objc_stubs: 0x4c440
+  __TEXT.__objc_methlist: 0x25598
   __TEXT.__const: 0xedf8
   __TEXT.__dlopen_cstrs: 0x86a
-  __TEXT.__gcc_except_tab: 0x5278
-  __TEXT.__cstring: 0x598f7
-  __TEXT.__oslogstring: 0x5211f
-  __TEXT.__objc_classname: 0x52de
-  __TEXT.__objc_methname: 0x69737
-  __TEXT.__objc_methtype: 0x10712
+  __TEXT.__gcc_except_tab: 0x52d0
+  __TEXT.__cstring: 0x59c17
+  __TEXT.__oslogstring: 0x52420
+  __TEXT.__objc_classname: 0x532e
+  __TEXT.__objc_methname: 0x69a8f
+  __TEXT.__objc_methtype: 0x10758
   __TEXT.__ustring: 0x1de
-  __TEXT.__unwind_info: 0xb598
+  __TEXT.__unwind_info: 0xb608
   __TEXT.__eh_frame: 0x48
-  __DATA_CONST.__const: 0x15788
-  __DATA_CONST.__cfstring: 0x13aa0
-  __DATA_CONST.__objc_classlist: 0xd78
+  __DATA_CONST.__const: 0x15850
+  __DATA_CONST.__cfstring: 0x13b80
+  __DATA_CONST.__objc_classlist: 0xd90
   __DATA_CONST.__objc_catlist: 0x638
   __DATA_CONST.__objc_protolist: 0x738
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0xa8
-  __DATA_CONST.__objc_superrefs: 0xb30
+  __DATA_CONST.__objc_superrefs: 0xb40
   __DATA_CONST.__objc_arraydata: 0x5f0
   __DATA_CONST.__objc_arrayobj: 0x1c8
   __DATA_CONST.__objc_intobj: 0x8b8

   __DATA_CONST.__objc_doubleobj: 0x30
   __DATA_CONST.__objc_floatobj: 0x30
   __DATA_CONST.__auth_got: 0x1d98
-  __DATA_CONST.__got: 0x4010
+  __DATA_CONST.__got: 0x4018
   __DATA_CONST.__auth_ptr: 0x28
-  __DATA.__objc_const: 0x36bd0
-  __DATA.__objc_selrefs: 0x16ad8
-  __DATA.__objc_ivar: 0x2988
-  __DATA.__objc_data: 0x86b0
+  __DATA.__objc_const: 0x36f78
+  __DATA.__objc_selrefs: 0x16b38
+  __DATA.__objc_ivar: 0x29bc
+  __DATA.__objc_data: 0x87a0
   __DATA.__data: 0x5e40
   __DATA.__bss: 0xee8
   __DATA.__common: 0xa18

   - /usr/lib/libobjc.A.dylib
   - /usr/lib/libresolv.9.dylib
   - /usr/lib/libz.1.dylib
-  Functions: 15593
+  Functions: 15623
   Symbols:   3101
-  CStrings:  29978
+  CStrings:  30035
 
CStrings:
+ "%s #IFToolbox no readiness answer for %{public}@ within %.1fs of creating the provider; reporting the toolbox as not ready"
+ "%s #IFToolbox readiness not reported yet for %{public}@; asset status carries the pending marker"
+ "%s #SiriAvailability Application installation changed, updating the Campo installation cache"
+ "%s #SiriAvailability Campo installation cache updated: installed=%{bool}d"
+ "%s #SiriAvailability recomputing: Campo installation changed to installed=%{bool}d"
+ "%s #SiriAvailability toolbox readiness not reported yet for %{public}@; %{public}@ (lastPublished isAvailable: %{public,bool}d, fromCurrentBoot: %{public,bool}d, mode: %{public}@, locale: %{public}@)"
+ "%s Recorded audio cleanup deadline overridden to %.1f s"
+ "%s Recording context for %@ outlived its session by %.0f s; removing its audio"
+ "%s Unusable %s directory path; skipping its cleanup for this session"
+ "%s Unusable speech audio directory path from %s; leaving it out (rdar://183886563)"
+ "-[ADAssetManager _beginAwaitingToolboxReadinessForLocale:]_block_invoke_2"
+ "-[ADCampoInstallationCache scheduleUpdate]_block_invoke"
+ "-[ADRecordedAudioCleaner _moveAsideAndSweepDirectories:]"
+ "-[ADRecordedAudioCleaner _removeRecordedAudioOfContexts:inDirectory:]_block_invoke"
+ "-[ADRecordedAudioCleaner _usableDirectoryPath:named:]"
+ "-[ADSiriCapabilitiesStore carryForwardPriorToolboxReadinessWhileAwaitingFreshResult:localeIdentifier:]"
+ "-[ADSiriCapabilitiesStore handleCampoInstallationCacheDidUpdate:]_block_invoke"
+ "43"
+ "@\"ADCampoInstallationCache\""
+ "@\"NSString\"8@?0"
+ "@32@0:8@16r*24"
+ "@56@0:8@?16@?24@?32@?40d48"
+ "ADCampoInstallationCache"
+ "ADCampoInstallationCacheDidUpdateNotification"
+ "ADCampoInstallationCacheIsInstalledKey"
+ "ADRecordedAudioCleaner"
+ "ADRecordedAudioCleanerRecording"
+ "MobileAssistantDaemons-3615.1.3"
+ "Recorded Audio Cleanup Deadline"
+ "RecordedAudio"
+ "T@\"CSSiriSpeechRecordingContext\",W,N,V_context"
+ "T@\"NSString\",C,N,V_sessionUUID"
+ "TB,GisInstalled,V_installed"
+ "TOOLBOX_PENDING"
+ "TrimmedAudio"
+ "_ADRecordedAudioCleanerOwnedAudioDeadline"
+ "_beginAwaitingToolboxReadinessForLocale:"
+ "_campoInstallationCache"
+ "_cleanupQueue"
+ "_installed"
+ "_keepsRecordedAudioProvider"
+ "_moveAsideAndSweepDirectories:"
+ "_ownedAudioDeadline"
+ "_recordedAudioDirectoryPathProvider"
+ "_removeRecordedAudioOfContexts:inDirectory:"
+ "_sessionUUID"
+ "_toolboxReadinessAwaitedLocales"
+ "_toolboxReadinessFirstAnswerBackstopSeconds"
+ "_trimmedAudioDirectoryPathProvider"
+ "_ttrAudioLoggingEnabledProvider"
+ "_usableDirectoryPath:named:"
+ "carrying the last known toolbox state (ready) forward for this pass"
+ "cleanUpAfterSessionEndedWithRecordingContexts:"
+ "fromCurrentBoot"
+ "handleCampoInstallationCacheDidUpdate:"
+ "https://seed.siri.apple.com"
+ "initWithTrimmedAudioDirectoryPathProvider:recordedAudioDirectoryPathProvider:ttrAudioLoggingEnabledProvider:keepsRecordedAudioProvider:ownedAudioDeadline:"
+ "installed"
+ "isTTRAudioAttachmentEnabled"
+ "reading it as not ready, as before"
+ "removeAudioLeftByAnEarlierProcess"
+ "scheduleUpdate"
+ "setInstalled:"
+ "setSessionUUID:"
+ "sharedCleaner"
- "%s #SiriAvailability Application installation changed, re-evaluating capabilities"
- "%s Unusable speech audio directory path from %s; skipping its cleanup for this session (rdar://183886563)"
- "ADCommandCenter.SpeechCaptureCleanupQueue"
- "MobileAssistantDaemons-3610.19.4.11.1"
- "_ADCommandCenterMoveSpeechAudioDirectoryAsideForCleanup"
- "_cleanUpAudioDirectoriesAsynchronously:"
- "siriAvailabilityOverXPCEnabled"
- "\xa1"
```
