## DumpPanic

> `/usr/libexec/DumpPanic`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__constg_swiftt`
- `__TEXT.__swift5_typeref`
- `__TEXT.__swift5_proto`
- `__TEXT.__eh_frame`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_arraydata`
- `__DATA_CONST.__objc_arrayobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__auth_ptr`
- `__DATA.__objc_data`

```diff

-41.60.3.0.0
-  __TEXT.__text: 0x2d474
-  __TEXT.__auth_stubs: 0x1270
-  __TEXT.__objc_stubs: 0x2700
+41.80.5.0.0
+  __TEXT.__text: 0x3a474
+  __TEXT.__auth_stubs: 0x1320
+  __TEXT.__objc_stubs: 0x2760
   __TEXT.__objc_methlist: 0x90c
-  __TEXT.__cstring: 0x2b3b
+  __TEXT.__cstring: 0x3fc5
   __TEXT.__objc_classname: 0x12c
   __TEXT.__objc_methtype: 0x55b
-  __TEXT.__objc_methname: 0x20bd
-  __TEXT.__const: 0x3c0
-  __TEXT.__gcc_except_tab: 0xbdc
-  __TEXT.__oslogstring: 0x4ec8
+  __TEXT.__objc_methname: 0x211d
+  __TEXT.__const: 0xe73
+  __TEXT.__gcc_except_tab: 0xdec
+  __TEXT.__oslogstring: 0x5148
   __TEXT.__ustring: 0x1c6
   __TEXT.__constg_swiftt: 0xdc
   __TEXT.__swift5_typeref: 0xc3

   __TEXT.__swift5_assocty: 0x18
   __TEXT.__swift5_proto: 0xc
   __TEXT.__swift5_types: 0x8
-  __TEXT.__unwind_info: 0x940
+  __TEXT.__unwind_info: 0xe90
   __TEXT.__eh_frame: 0xa0
-  __DATA_CONST.__const: 0x7a0
-  __DATA_CONST.__cfstring: 0x2440
+  __DATA_CONST.__const: 0x2308
+  __DATA_CONST.__cfstring: 0x29e0
   __DATA_CONST.__objc_classlist: 0x70
   __DATA_CONST.__objc_protolist: 0x10
   __DATA_CONST.__objc_imageinfo: 0x8

   __DATA_CONST.__objc_arrayobj: 0xc0
   __DATA_CONST.__objc_dictobj: 0x78
   __DATA_CONST.__objc_intobj: 0x78
-  __DATA_CONST.__auth_got: 0x950
-  __DATA_CONST.__got: 0x2c0
+  __DATA_CONST.__auth_got: 0x9a8
+  __DATA_CONST.__got: 0x2c8
   __DATA_CONST.__auth_ptr: 0xd0
-  __DATA.__objc_const: 0x11a0
-  __DATA.__objc_selrefs: 0xb40
-  __DATA.__objc_ivar: 0xac
+  __DATA.__objc_const: 0x11c8
+  __DATA.__objc_selrefs: 0xb58
+  __DATA.__objc_ivar: 0xb0
   __DATA.__objc_data: 0x568
-  __DATA.__data: 0x3e0
+  __DATA.__data: 0x400
   __DATA.__common: 0x28
   __DATA.__bss: 0xc38
   __INFO_FILTER.__disable: 0x0

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 915
-  Symbols:   430
-  CStrings:  1379
+  Functions: 1263
+  Symbols:   445
+  CStrings:  1764
 
Symbols:
+ _CFDataGetLength
+ __ZNSt3__122__libcpp_verbose_abortEPKcz
+ __ZSt7nothrow
+ __ZTVN10__cxxabiv117__class_type_infoE
+ __ZTVN10__cxxabiv120__si_class_type_infoE
+ __ZdaPvSt19__type_descriptor_t
+ __ZdlPvSt19__type_descriptor_t
+ __ZnamRKSt9nothrow_t
+ __ZnwmRKSt9nothrow_t
+ __ZnwmSt19__type_descriptor_t
+ ___cxa_pure_virtual
+ ___tolower
+ _objc_retain_x28
+ _strlen
+ _vsnprintf
CStrings:
+ "  %04zx  %s  |%s|\n"
+ "  -t, --intentional-panic\n              treat all inputs as intentional panic / test data\n\n"
+ " %02x%02x%02x%02x-%02x%02x-%02x%02x-%02x%02x-%02x%02x%02x%02x%02x%02x"
+ " %s="
+ " %s=%s"
+ " (0x%llx)\n"
+ " | "
+ "\""
+ "\"\n"
+ "\"%02x%02x%02x%02x-%02x%02x-%02x%02x-%02x%02x-%02x%02x%02x%02x%02x%02x\""
+ "\"%c%c%c%c\""
+ "\"%c%c%c%c%c%c%c%c\""
+ "\"%s\""
+ "\"%s\": "
+ "\"%u%%\""
+ "\"%u.%u\""
+ "\"0x%016llx\""
+ "\"0x%02x\""
+ "\"0x%04x\""
+ "\"0x%08x\""
+ "\"0x%llx\""
+ "\"name\": \"%s\""
+ "\"name\": \"Unknown(0x%llx)\""
+ "\"raw\": %s, "
+ "\"raw\": %s, \"bits\": ["
+ "\"}"
+ "%-*s: "
+ "%-*s: \""
+ "%-*s: \"%s\" (0x%llx)\n"
+ "%-*s: %02x%02x%02x%02x-%02x%02x-%02x%02x-%02x%02x-%02x%02x%02x%02x%02x%02x\n"
+ "%-*s: %s\n"
+ "%-*s: (%zu bytes)\n"
+ "%-*s: Unknown(0x%llx)\n"
+ "%llu"
+ "%s (level %u)"
+ "%s:\n"
+ "%u%%"
+ "'%c%c%c%c%c%c%c%c'"
+ "'%c%c%c%c'"
+ "(unknown IOP)"
+ "(unnamed)"
+ "(unrecognised frame_size)"
+ ",\n"
+ "0123456789abcdef"
+ "0x%016llx"
+ "0x%02x"
+ "0x%03x"
+ "0x%04x"
+ "0x%08x"
+ "0x%llx"
+ "=== %s (%c%c%c%c v%u.%u) ===\n"
+ "AIA"
+ "AP-requested crash"
+ "AWL"
+ "Access Flag fault (page)"
+ "Access Flag fault (section)"
+ "Access flag fault"
+ "Active Channel Valid"
+ "Add to panic"
+ "Address invalid"
+ "Agent Count"
+ "Agent Header"
+ "Agent ID"
+ "Agent Num"
+ "Alignment fault"
+ "Asynchronous external abort"
+ "Asynchronous parity error on memory access"
+ "Awake"
+ "BFSR"
+ "BRK"
+ "BRK instruction"
+ "Busy"
+ "CFSR"
+ "Command"
+ "Coprocessor abort (implementation defined)"
+ "Crashlog Header"
+ "DACCVIOL: data access violation"
+ "DATA ABORT"
+ "DIVBYZERO: divide by zero"
+ "Data"
+ "Data Abort (lower EL)"
+ "Data Abort (same EL)"
+ "Data ID"
+ "Debug"
+ "Debug event"
+ "DecodeError"
+ "Decoded JSON for RTKit crashlog from %{public}@ is not parseable: %{public}@"
+ "Decoded RTKit crashlog from %{public}@: severity %{public}@, exception 0x%04x, agents %{public}@"
+ "DecodedData"
+ "Development"
+ "Domain fault"
+ "Domain fault (page)"
+ "Domain fault (section)"
+ "EC=0x%02x (%s) IL=%u ISS=0x%06x"
+ "Embedded panic data could not be decoded; see the notes field in the full panic report for details."
+ "Erase"
+ "Exception"
+ "FAR"
+ "FAR Physical"
+ "FIQ"
+ "FP invalid"
+ "FP null"
+ "FSR"
+ "Fail"
+ "Failed to encode RTKit crashlog from %{public}@ to base64"
+ "First Crash Agent ID"
+ "First Crash Agent Num"
+ "Flags"
+ "Floating point"
+ "Floating-point exception"
+ "Force Reset"
+ "Frame"
+ "Frame Size"
+ "HARDFAULT"
+ "HiPri task"
+ "IACCVIOL: instruction access violation"
+ "IBUSERR: instruction bus error"
+ "IMPRECISERR: imprecise data bus error"
+ "INVPC: invalid PC on exception return"
+ "INVSTATE: invalid state"
+ "IRQ"
+ "Illegal Execution State"
+ "Inbox not ready"
+ "Inbox overflow"
+ "Incoming"
+ "Instruction Abort (lower EL)"
+ "Instruction Abort (same EL)"
+ "Instruction cache maintenance fault"
+ "Interrupt"
+ "LSPERR: fault during lazy FP save"
+ "Lockdown (implementation defined)"
+ "MLSPERR: fault during lazy FP save"
+ "MMFSR"
+ "MSR/MRS/System instruction"
+ "MSTKERR: fault on stacking"
+ "MUNSTKERR: fault on unstacking"
+ "Mailbox error"
+ "Memory access asynchronous parity error"
+ "Memory access synchronous parity error"
+ "Message"
+ "Multi-Agent Crashlog"
+ "Multi-agent crashlog names an NMI'd agent (exception 0x%04x) as the first crash -- producer bug?"
+ "NMI"
+ "NMI FIQ"
+ "NMI crash"
+ "NMI message crash"
+ "NMI message log"
+ "NOCP: no coprocessor"
+ "Nested Exception"
+ "Nested PC"
+ "No RTKit crashlog to process for %{public}@"
+ "No error"
+ "No response"
+ "Non-fatal crashlog"
+ "None"
+ "Other"
+ "Outbox not ready"
+ "Outbox overflow"
+ "Outbox underflow"
+ "Outbox uninit"
+ "Outgoing"
+ "Overflow"
+ "PANIC"
+ "PC"
+ "PC Alignment fault"
+ "PRECISERR: precise data bus error"
+ "PREFETCH ABORT"
+ "Panic"
+ "Payload"
+ "Payload size"
+ "Permission fault"
+ "Permission fault (page)"
+ "Permission fault (section)"
+ "Polling"
+ "Proxy host log"
+ "RTKit crashlog from %{public}@ decoded incompletely (flags 0x%08x): %{public}@"
+ "RTKit crashlog from %{public}@ did not decode: %{public}@"
+ "RTKit crashlog from %{public}@ not decoded: %{public}@"
+ "RTKit crashlog panic string from %{public}@ is not valid UTF-8"
+ "Read"
+ "Recoverable Panic"
+ "Register Frame (ARMv7-A)"
+ "Register Frame (ARMv8-R)"
+ "Register Frame (ARMv8/v9)"
+ "Register Frame (Cortex-M)"
+ "Register Frame (RISC-V RV32I)"
+ "Register Frame (cL4)"
+ "Release"
+ "Response"
+ "SERROR"
+ "SError"
+ "SError interrupt"
+ "SIMD/FP register access"
+ "SOCD report is not AWL platform data, type: %d, expected: %d"
+ "SOCD report too small for AWLData header: %zu < %zu"
+ "SOCD report too small for AWLDataPlatform_v%d: %zu < %zu"
+ "SP Alignment fault"
+ "STKERR: fault on stacking"
+ "STKOF: stack overflow"
+ "SVC"
+ "Severity"
+ "Stack check fault"
+ "Stack guard fault"
+ "Success"
+ "Synchronous external abort"
+ "Synchronous external abort (table walk)"
+ "Synchronous parity error (table walk)"
+ "Synchronous parity error on memory access"
+ "Syndrome"
+ "TB,V_intentional_panic"
+ "TLB conflict abort"
+ "The platform data version is too old, version: %d, minimum: 3"
+ "Trace Buffer"
+ "Translation fault"
+ "Translation fault (page)"
+ "Translation fault (section)"
+ "Translation table walk ext abort (L1)"
+ "Translation table walk ext abort (L2)"
+ "Translation table walk parity error (L1)"
+ "Translation table walk parity error (L2)"
+ "Truncated"
+ "UFSR"
+ "UNALIGNED: unaligned memory access"
+ "UNDEF"
+ "UNDEFINSTR: undefined instruction"
+ "UNSTKERR: fault on unstacking"
+ "Unhandled SWI"
+ "Unknown"
+ "Unknown exception"
+ "Unknown platform data version: %d, decoding as v4"
+ "Unknown reason"
+ "Unknown(0x%llx)"
+ "Verify Failed"
+ "WFI or WFE instruction"
+ "Warning"
+ "Watchpoint"
+ "Write"
+ "[\n"
+ "[%@]"
+ "[%u]:\n"
+ "\\u%04x"
+ "]"
+ "]}"
+ "_intentional_panic"
+ "a0"
+ "a1"
+ "a2"
+ "a3"
+ "a4"
+ "a5"
+ "a6"
+ "a7"
+ "agent_count"
+ "agent_id"
+ "agent_version_unsupported"
+ "all_agents_failed"
+ "bad_function_call was thrown in -fno-exceptions mode"
+ "breakpoint"
+ "buffer_too_small"
+ "cfsr"
+ "control"
+ "corrupted_data"
+ "cpacr"
+ "data abort"
+ "dataUsingEncoding:"
+ "depth_exceeded"
+ "engine_unavailable"
+ "esr"
+ "exc_return"
+ "exception_flags"
+ "exception_number"
+ "exception_type"
+ "extra"
+ "f%d"
+ "failed to delete dumppanic in boot-args"
+ "false"
+ "far"
+ "far_physical"
+ "fatal"
+ "first_crash_agent"
+ "first_crash_chain"
+ "first_crash_depth"
+ "flag_coop"
+ "flag_restore_irq"
+ "floating point"
+ "flow error"
+ "footer_mismatch"
+ "force reset"
+ "fpcr"
+ "fpexc"
+ "fpmr"
+ "fpscr"
+ "fpsr"
+ "fpstatus"
+ "fsr"
+ "gp"
+ "hard fault"
+ "hs:i:p:r:b:e:o:t"
+ "incomplete_log"
+ "index"
+ "initWithUTF8String:"
+ "initial"
+ "intentional-panic"
+ "intentional_panic"
+ "intstatus"
+ "invalid_param"
+ "invalid_signature"
+ "is_fatal"
+ "kernel panic"
+ "lr"
+ "nested"
+ "no-coredump"
+ "non_fatal"
+ "none"
+ "numberWithBool:"
+ "panic recovery"
+ "pc"
+ "prefetch abort"
+ "priority_masks"
+ "proxy host log"
+ "psr"
+ "r%d"
+ "r0"
+ "r1"
+ "r10"
+ "r11"
+ "r12"
+ "r2"
+ "r3"
+ "r4"
+ "r5"
+ "r6"
+ "r7"
+ "r8"
+ "r9"
+ "ra"
+ "recoverable"
+ "reset/none"
+ "s0"
+ "s1"
+ "s10"
+ "s11"
+ "s2"
+ "s3"
+ "s4"
+ "s5"
+ "s6"
+ "s7"
+ "s8"
+ "s9"
+ "scratch"
+ "section decoder registration failed (%u)"
+ "section_size_invalid"
+ "sections"
+ "setIntentional_panic:"
+ "severity"
+ "signature"
+ "sp"
+ "stack check fault"
+ "stack guard fault"
+ "t0"
+ "t1"
+ "t2"
+ "t3"
+ "t4"
+ "t5"
+ "t6"
+ "total_leaf_agent_count"
+ "tp"
+ "true"
+ "truncated"
+ "truncated_log"
+ "undefined instruction"
+ "unknown (%u)"
+ "unknown HW exception"
+ "unknown section"
+ "unknown_section"
+ "unsupported_version"
+ "user_log"
+ "warning_flags"
+ "warnings"
+ "watchpoint"
+ "x%d"
+ "x%d/%s"
+ "x%u"
+ "xpsr"
+ "zero"
+ "{"
+ "{\n"
+ "{\"len\": %zu, \"hex\": \""
+ "{\"len\": %zu, \"hex\": \"\"}"
+ "|"
+ "}"
+ "}\n"
+ "}\n{"
+ "},\n{"
- "%02llX"
- "Empty RTKit crashlog data"
- "Failed to decode embedded panic data"
- "Failed to encode RTKit crashlog data to base64"
- "Invalid parameters for RTKit crashlog processing"
- "SOCD report too small for AWLDataPlatform_v3: %zu < %zu"
- "Successfully processed RTKit crashlog data (%zu bytes)"
- "The platform data is not with expected version, version: %d, expected: %d"
- "deleteBootArgDumppanic"
- "hs:i:p:r:b:e:o:"
- "initWithCString:encoding:"
```
