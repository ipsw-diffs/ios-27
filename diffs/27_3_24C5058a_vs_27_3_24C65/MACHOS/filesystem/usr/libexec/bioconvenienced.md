## bioconvenienced

> `/usr/libexec/bioconvenienced`

### Sections with Same Size but Changed Content

- `__TEXT.__swift5_capture`
- `__TEXT.__swift5_types`
- `__TEXT.__swift5_assocty`
- `__TEXT.__swift5_proto`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift_as_entry`
- `__TEXT.__swift_as_ret`
- `__TEXT.__swift_as_cont`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_mpenum`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__const`
- `__DATA_CONST.__cfstring`

```diff

   __TEXT.__swift5_reflstr: 0xcff
   __TEXT.__swift5_fieldmd: 0x99c
   __TEXT.__swift5_builtin: 0x78
-  __TEXT.__oslogstring: 0x32de
+  __TEXT.__oslogstring: 0x32be
   __TEXT.__swift5_capture: 0x7e0
   __TEXT.__cstring: 0xd58
   __TEXT.__swift5_types: 0x8c
CStrings:
+ "%{public}s: Conclave service unavailable, version: BioConvenience-26~36, function: disableAndRemoveAllEnrollments(caller:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 719"
+ "AssertMacros: kBioConvenienceLogSubsystem as String == bioConvenienceSubsystem, version: BioConvenience-26~36, os_log subsystem drift: the bridging header and BioConvenienceCommonTypes disagree, function: BKDMInitialize(), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 2230"
+ "AssertMacros: outcome.perceptionMatched == perceptionMatched, version: BioConvenience-26~36, Perception/exclave disagree on the match: perception=%{bool,public}d op=%{public}s outcome=%{public}s %{private}s, function: reportVerdictAgreement(perceptionMatched:outcome:operationID:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 2194"
+ "Conclave service unavailable, version: BioConvenience-26~36, function: performGetProtectedConfigCommand(_:outSetCfg:outEffectiveCfg:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 1830"
+ "Conclave service unavailable, version: BioConvenience-26~36, function: performSetProtectedConfigCommand(_:cfg:authData:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 1912"
+ "Conclave service unavailable, version: BioConvenience-26~36, function: withdrawUnlockConvenience(), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 2015"
+ "cachedIdentities is nil, version: BioConvenience-26~36, function: loadCatacomb(), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 475"
+ "exclave has no record of op=%{public}s — the posting was lost, refused, or aged out, perception=%{bool,public}d, version: BioConvenience-26~36, function: reportVerdictAgreement(perceptionMatched:outcome:operationID:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 2177"
+ "exclave outcome for op=%{public}s still in flight at lookup — unlock outcome unknown, perception=%{bool,public}d, version: BioConvenience-26~36, function: reportVerdictAgreement(perceptionMatched:outcome:operationID:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 2182"
+ "exclave unreachable for op=%{public}s: %{public}s — no recorded verdict to compare against Perception's, version: BioConvenience-26~36, function: reportVerdictAgreement(perceptionMatched:outcome:operationID:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 2172"
+ "info pointer is nil, version: BioConvenience-26~36, function: performGetBiometrickitdInfoCommand(_:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 1735"
+ "keystore-notify %{public}s: Conclave service unavailable, version: BioConvenience-26~36, function: reconcileExclaveState(triggeredBy:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 263"
+ "matchTask -> .progress as the verdict %{public}s, version: BioConvenience-26~36, function: runMatchAttempt(_:attempt:client:matchStartedAt:signpostID:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 1262"
+ "matchTask -> @unknown result %{public}s, version: BioConvenience-26~36, function: runMatchAttempt(_:attempt:client:matchStartedAt:signpostID:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 1266"
+ "no bioOpsQueue, version: BioConvenience-26~36, function: enableMatchAutoRetry(_:withClient:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 1305"
+ "operation is nil, version: BioConvenience-26~36, function: performMatchCommand(_:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 923"
+ "operation is not BiometricMatchOperationConvenience, version: BioConvenience-26~36, function: initMatchOperation(_:filter:options:client:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 900"
- "%{public}s: Conclave service unavailable, version: BioConvenience-26~148, function: disableAndRemoveAllEnrollments(caller:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 719"
- "AssertMacros: kBioConvenienceLogSubsystem as String == bioConvenienceSubsystem, version: BioConvenience-26~148, os_log subsystem drift: the bridging header and BioConvenienceCommonTypes disagree, function: BKDMInitialize(), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 2230"
- "AssertMacros: outcome.perceptionMatched == perceptionMatched, version: BioConvenience-26~148, Perception/exclave disagree on the match: perception=%{bool,public}d op=%{public}s outcome=%{public}s %{private}s, function: reportVerdictAgreement(perceptionMatched:outcome:operationID:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 2194"
- "Conclave service unavailable, version: BioConvenience-26~148, function: performGetProtectedConfigCommand(_:outSetCfg:outEffectiveCfg:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 1830"
- "Conclave service unavailable, version: BioConvenience-26~148, function: performSetProtectedConfigCommand(_:cfg:authData:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 1912"
- "Conclave service unavailable, version: BioConvenience-26~148, function: withdrawUnlockConvenience(), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 2015"
- "cachedIdentities is nil, version: BioConvenience-26~148, function: loadCatacomb(), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 475"
- "exclave has no record of op=%{public}s — the posting was lost, refused, or aged out, perception=%{bool,public}d, version: BioConvenience-26~148, function: reportVerdictAgreement(perceptionMatched:outcome:operationID:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 2177"
- "exclave outcome for op=%{public}s still in flight at lookup — unlock outcome unknown, perception=%{bool,public}d, version: BioConvenience-26~148, function: reportVerdictAgreement(perceptionMatched:outcome:operationID:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 2182"
- "exclave unreachable for op=%{public}s: %{public}s — no recorded verdict to compare against Perception's, version: BioConvenience-26~148, function: reportVerdictAgreement(perceptionMatched:outcome:operationID:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 2172"
- "info pointer is nil, version: BioConvenience-26~148, function: performGetBiometrickitdInfoCommand(_:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 1735"
- "keystore-notify %{public}s: Conclave service unavailable, version: BioConvenience-26~148, function: reconcileExclaveState(triggeredBy:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 263"
- "matchTask -> .progress as the verdict %{public}s, version: BioConvenience-26~148, function: runMatchAttempt(_:attempt:client:matchStartedAt:signpostID:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 1262"
- "matchTask -> @unknown result %{public}s, version: BioConvenience-26~148, function: runMatchAttempt(_:attempt:client:matchStartedAt:signpostID:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 1266"
- "no bioOpsQueue, version: BioConvenience-26~148, function: enableMatchAutoRetry(_:withClient:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 1305"
- "operation is nil, version: BioConvenience-26~148, function: performMatchCommand(_:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 923"
- "operation is not BiometricMatchOperationConvenience, version: BioConvenience-26~148, function: initMatchOperation(_:filter:options:client:), file: bioconvenienced/BiometricKitXPCServerConvenience.swift, line: 900"
```
