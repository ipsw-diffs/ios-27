## wifip2pd

> `/usr/libexec/wifip2pd`

### Sections with Same Size but Changed Content

- `__TEXT.__objc_methlist`
- `__TEXT.__swift5_entry`
- `__TEXT.__swift5_protos`
- `__TEXT.__swift5_mpenum`
- `__DATA_CONST.__cfstring`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__got`
- `__DATA.__objc_selrefs`
- `__DATA.__objc_data`

```diff

-889.6.0.0.0
-  __TEXT.__text: 0x5ead70
-  __TEXT.__auth_stubs: 0x51e0
+891.1.0.0.0
+  __TEXT.__text: 0x5eeeac
+  __TEXT.__auth_stubs: 0x5230
   __TEXT.__objc_stubs: 0x4740
   __TEXT.__objc_methlist: 0x1bfc
-  __TEXT.__const: 0x404c0
-  __TEXT.__swift5_typeref: 0xd36d
+  __TEXT.__const: 0x40520
+  __TEXT.__swift5_typeref: 0xd5dd
   __TEXT.__swift5_entry: 0x8
-  __TEXT.__cstring: 0xfa2a
-  __TEXT.__oslogstring: 0x22a6c
-  __TEXT.__constg_swiftt: 0x10444
-  __TEXT.__swift5_fieldmd: 0x16a14
-  __TEXT.__swift5_types: 0x12e0
-  __TEXT.__swift5_builtin: 0x1748
-  __TEXT.__swift5_reflstr: 0x14c59
-  __TEXT.__swift5_assocty: 0x2d78
-  __TEXT.__swift5_proto: 0x3074
+  __TEXT.__cstring: 0xfa6a
+  __TEXT.__oslogstring: 0x22bdc
+  __TEXT.__constg_swiftt: 0x10424
+  __TEXT.__swift5_fieldmd: 0x16a2c
+  __TEXT.__swift5_types: 0x12dc
+  __TEXT.__swift5_builtin: 0x1734
+  __TEXT.__swift5_reflstr: 0x14c99
+  __TEXT.__swift5_assocty: 0x2d60
+  __TEXT.__swift5_proto: 0x306c
   __TEXT.__objc_classname: 0x10f7
   __TEXT.__objc_methtype: 0x2347
   __TEXT.__swift5_protos: 0x108
-  __TEXT.__swift5_capture: 0x8164
-  __TEXT.__objc_methname: 0xa3c5
+  __TEXT.__swift5_capture: 0x820c
+  __TEXT.__objc_methname: 0xa405
   __TEXT.__swift5_mpenum: 0x1a8
-  __TEXT.__swift_as_entry: 0x20c
-  __TEXT.__swift_as_ret: 0x174
-  __TEXT.__swift_as_cont: 0x608
-  __TEXT.__unwind_info: 0x108e8
-  __TEXT.__eh_frame: 0x1e8fc
-  __DATA_CONST.__const: 0x3a2c8
+  __TEXT.__swift_as_entry: 0x220
+  __TEXT.__swift_as_ret: 0x188
+  __TEXT.__swift_as_cont: 0x62c
+  __TEXT.__unwind_info: 0x109b0
+  __TEXT.__eh_frame: 0x1eb34
+  __DATA_CONST.__const: 0x3a410
   __DATA_CONST.__cfstring: 0x20
   __DATA_CONST.__objc_classlist: 0x1e0
   __DATA_CONST.__objc_protolist: 0x2f0
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x178
-  __DATA_CONST.__auth_got: 0x28f8
+  __DATA_CONST.__auth_got: 0x2920
   __DATA_CONST.__got: 0x1030
-  __DATA_CONST.__auth_ptr: 0x7948
-  __DATA.__objc_const: 0xad18
+  __DATA_CONST.__auth_ptr: 0x79b8
+  __DATA.__objc_const: 0xad58
   __DATA.__objc_selrefs: 0x16e8
   __DATA.__objc_data: 0x1920
-  __DATA.__data: 0x15120
-  __DATA.__bss: 0x5e2d0
+  __DATA.__data: 0x15150
+  __DATA.__bss: 0x5e1d0
   __DATA.__common: 0xbb0
   - /System/Library/Frameworks/Combine.framework/Combine
   - /System/Library/Frameworks/CoreBluetooth.framework/CoreBluetooth

   - /usr/lib/swift/libswift_DarwinFoundation1.dylib
   - /usr/lib/swift/libswiftos.dylib
   - /usr/lib/swift/libswiftsimd.dylib
-  Functions: 25026
-  Symbols:   2311
-  CStrings:  5542
+  Functions: 25070
+  Symbols:   2316
+  CStrings:  5551
 
Symbols:
+ _$sSh5unionyShyxGqd__n7ElementQyd__RszSTRd__lF
+ _$sSo17OS_dispatch_groupC8DispatchE6notify3qos5flags5queue7executeyAC0D3QoSV_AC0D13WorkItemFlagsVSo0a1_b1_H0CyyXBtF
+ _dispatch_group_create
+ _dispatch_group_enter
+ _dispatch_group_leave
CStrings:
+ ", datapathInitiators: "
+ ", datapathResponders: "
+ "082430c221819a26288c96632209e9c57d985a72eec5a5666f2302c60c846623"
+ "79f7937a78afa4c8cfdb2e3ee6a79a9aebdda038359676545f2acfe16ea76459"
+ "Cannot defer the sleep acknowledgement, disabling NAN for sleep without waiting for datapaths to terminate"
+ "Datapaths terminated, disabling NAN for sleep"
+ "Timed out waiting for datapaths to terminate before sleep"
+ "Waiting for %ld datapaths to terminate before disabling NAN for sleep"
+ "WiFiP2P-891.1 Dec 03 2026 19:12:02"
+ "Woke before datapaths terminated for sleep, keeping NAN enabled"
+ "pendingSleepAcknowledgement"
+ "sleepDatapathTermination"
+ "{\n  \"8940017e256908696368b0a05d6cec711fed9d654fa7865d6ec65b7a2dce2c34\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\"\n      ],\n      \"ClientID\": [\n        \"ASKAdvertiser\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    }\n  },\n  \"e96ea812ccfad4af7c7ef658342e32af50268769db94b2083a0f3bd334d97518\": {\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"NoConsoleUser\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    }\n  },\n  \"29b19572e47a14700429771f792a1fa52719a9f1fb6ff33aae25b8b2c5b24cb6\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"macOS\"\n      ],\n      \"ClientID\": [\n        \"Airplay\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    }\n  },\n  \"89221479604ab6554469969f3c4b81d1a31e640febeb9a5e9380aba13c956db1\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\"\n      ],\n      \"ClientID\": [\n        \"ASK\",\n        \"DDUI\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    }\n  },\n  \"4e5ecd1ed15bcde01ae317e3b0eb6a4aa0d0dd77e896ed2ea0817f0f42dd9cf5\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"tvOS\"\n      ],\n      \"ClientID\": [\n        \"Airplay\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"tvOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Timeout\": 120,\n      \"Platforms\": [\n        \"iOS\",\n        \"tvOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"tvOS\"\n      ]\n    }\n  },\n  \"a3ed8761ed90db094baefbacc57112207e4edfeb60e2fc70c498a97003c67e13\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\"\n      ],\n      \"ClientID\": [\n        \"MARS\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    }\n  },\n  \"484b5816c595f0c13aa466b75d1f004bc0f8e6204785476696a9b65723787511\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\",\n        \"tvOS\",\n        \"visionOS\"\n      ],\n      \"ClientID\": [\n        \"CLI\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\",\n        \"tvOS\",\n        \"visionOS\",\n        \"watchOS\"\n      ]\n    },\n    \"TDS\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\",\n        \"tvOS\",\n        \"visionOS\",\n        \"watchOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\",\n        \"tvOS\",\n        \"visionOS\",\n        \"watchOS\"\n      ]\n    }\n  },\n  \"d03ce089946abbbbab94e504eb551c5275541ffecbbde8cdc8213f7e572961c6\": {\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"visionOS\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"visionOS\"\n      ]\n    }\n  },\n  \"d1c35bca428eb80a92ee674e4ed72f4d8a533b027201f0ee95527bdb13235b1e\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ],\n      \"ClientID\": [\n        \"Airplay\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ],\n      \"Timeout\": 120\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    }\n  },\n  \"a5dc97a166e8075cb89ab34f09412aa5d86a5d9741e76dea674dca51d7496a4a\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ],\n      \"ClientID\": [\n        \"Terminus\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    }\n  },\n  \"a2597d36c19793254498ed4e440c5750d42fc78a3b4f74313a5590dbfd08c5fe\": {\n    \"Publish\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    }\n  },\n  \"9ea71387db61fa8e61a9ebaa038faf602fbc88bd18a9e3d57ec6b29c805a70a9\": {\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"NoConsoleUser\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    }\n  },\n  \"79b449d191f948b94e09a3080ac83a1e3376c3eed2d8599d54eefbcfda1f299e\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\"\n      ],\n      \"ClientID\": [\n        \"Migration\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    }\n  }\n}"
+ "{\n  \"WiFiAwareAllowedBundleIds\": {\n    \"b60902085d9f359963c308f342296e28bd7b4188871df05e7d14f1e24ec3c00e\": {\n      \"WiFiAwareServices\": {\n        \"67c9b92ad80efa7a5735697f93d57792b2228da565f4257ccce377d840c0bc63\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"3a88d2b9ab6988dbd55b5261c22421a2728e4dc97de207678c826d11f0f4ef62\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"3446f6bd0c8a9ca2516bb7e0dcd4f7a9321ccf406d5659079993ce321f5c8708\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"872d0a6d2f3e6cc9afc7f159e39e81203e8c376e9ebaed7f4cf8e112f647b532\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"2989a55edf05d4831778149c2245d16d0cb96d681a5fe1163c148baac6c7a6e5\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"56671cab0984cb48ebb683892a70ccf5a9159040f42545d0ce6582e6408ee292\": {\n          \"Subscribable\": {},\n          \"Publishable\": {}\n        },\n        \"2d028385f0edcf7fa489b8bf446384ae3235da76fd6eeba08f12eb736669f70f\": {\n          \"Subscribable\": {},\n          \"Publishable\": {}\n        },\n        \"edc1d28da9dd01384e31681ea419041160ff904a33c78e06d1dec109388d7a1b\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"0816af698240e3922b357ca307377c397d6e96c1e4554d8a00c3e98027411524\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"d320cb6a8ece289d555964f3d5c9a5a873abdb56956f78e52e4dcc89c2a4b7bf\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        }\n      }\n    },\n    \"5bd941b0a6ba569d9baadb12fe57f37b56b46d429197d5aec758daf8b03a00c2\": {\n      \"WiFiAwareServices\": {\n        \"267b9a8ed337e5e4a1c67f5c00d5178ba54976c6653fc127baf95a2aab37cb11\": {\n          \"Publishable\": {}\n        }\n      }\n    },\n    \"6f70dc8066b141d3cef1434adc8a0b7bf294a57c30f8983b843cbf93e7290105\": {\n      \"WiFiAwareServices\": {\n        \"084240f8622a632b11ef6d1c961f48231456752e109cc66ed415fefe4a78b678\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        }\n      }\n    },\n    \"fdc35a20c231aa432310db0bb540156180163594dab131dc6c9dce080902b4f6\": {\n      \"WiFiAwareServices\": {\n        \"9c47358096c2e359ff22e32b20aebe9bd155915ea55186af8645a9cc0142b88f\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"1731b0f8e529510f7d933018382e5fb30bd2f2453cbdbf3d0ab4ac7bb533a569\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        }\n      }\n    },\n    \"641bd2cbc60181174861646c3bf388eaa850cb0aea563973d94b5908f4b1b5b2\": {\n      \"WiFiAwareServices\": {\n        \"267b9a8ed337e5e4a1c67f5c00d5178ba54976c6653fc127baf95a2aab37cb11\": {\n          \"Subscribable\": {}\n        }\n      }\n    },\n    \"3386eb32b874f17840ffd1f616a47d24af717dc2f73de99943df1dfd7d38f703\": {\n      \"WiFiAwareServices\": {\n        \"084240f8622a632b11ef6d1c961f48231456752e109cc66ed415fefe4a78b678\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        }\n      }\n    }\n  }\n}"
- "00496afe17a789a30360cb81f935c4f7635cb73b9c76e084e877e526c8a0a176"
- "2ef0664c0817bffbab5b242b9814f0badf90001bc452b60ec9b452c99a0fa9b7"
- "WiFiP2P-889.6 Nov 14 2026 20:11:06"
- "{\n  \"0988c44084272df1c044f459967e4df8947595f17f1a531a90f8b4473779047e\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\"\n      ],\n      \"ClientID\": [\n        \"ASKAdvertiser\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    }\n  },\n  \"06101aa91e28b6b3dfb4a807d7643d311e7d43a68e75af59f8d87d9cf3182dda\": {\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"NoConsoleUser\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    }\n  },\n  \"eaadc6056911bb9bc11138203e82f9ec36d8c2274b7b9d7ab66e66678defb554\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"macOS\"\n      ],\n      \"ClientID\": [\n        \"Airplay\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    }\n  },\n  \"98755aa011a61095ee181a5efc4eb3c27bd22fe243142d4871353f6d87253755\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\"\n      ],\n      \"ClientID\": [\n        \"ASK\",\n        \"DDUI\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    }\n  },\n  \"bfd663314acb2824d31b2f923a466ed845405787a5d682ca954042a0ab3c5f2e\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"tvOS\"\n      ],\n      \"ClientID\": [\n        \"Airplay\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"tvOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Timeout\": 120,\n      \"Platforms\": [\n        \"iOS\",\n        \"tvOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"tvOS\"\n      ]\n    }\n  },\n  \"e288acc790dbee536841bb78fa47da62c64e3728eaf89e24c8bc06b7aa9bd0d8\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\"\n      ],\n      \"ClientID\": [\n        \"MARS\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    }\n  },\n  \"5117b15f4ed43e24ebddff29517a58c3038b22ab93b68e298e2f7adb4eff865a\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\",\n        \"tvOS\",\n        \"visionOS\"\n      ],\n      \"ClientID\": [\n        \"CLI\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\",\n        \"tvOS\",\n        \"visionOS\",\n        \"watchOS\"\n      ]\n    },\n    \"TDS\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\",\n        \"tvOS\",\n        \"visionOS\",\n        \"watchOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\",\n        \"tvOS\",\n        \"visionOS\",\n        \"watchOS\"\n      ]\n    }\n  },\n  \"806391fe540eebeb97b0c81a78aa29289222b1e8ea379ccda3658caafeca1269\": {\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"visionOS\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"visionOS\"\n      ]\n    }\n  },\n  \"a0583b0342a9de1d4cafbe6820f11cd4789f5d97132c7733741532c554fb0900\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ],\n      \"ClientID\": [\n        \"Airplay\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ],\n      \"Timeout\": 120\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    }\n  },\n  \"4ed7bc06f5f60ad29f3da6dbbd067b3bfc67149de5b22873231dbcfc7cfcba1e\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ],\n      \"ClientID\": [\n        \"Terminus\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"tvOS\"\n      ]\n    }\n  },\n  \"e3d5de2899195d7f5bdd92c6988fbc5ec7e2d6ae0394eeb8d7ed2725bf5d6038\": {\n    \"Publish\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"macOS\"\n      ]\n    }\n  },\n  \"10e1e9128ee20b90f56d10bdd76138884d0aafe900afef3703f966104e831b9f\": {\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"NoConsoleUser\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\",\n        \"macOS\"\n      ]\n    }\n  },\n  \"c4bb2c67a7c32b37ea1d42b1b1aeafeb307175e5eaacad6c3c62bb817e1b1792\": {\n    \"Pairing\": {\n      \"Platforms\": [\n        \"iOS\"\n      ],\n      \"ClientID\": [\n        \"Migration\"\n      ]\n    },\n    \"Datapath\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Publish\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    },\n    \"Subscribe\": {\n      \"Platforms\": [\n        \"iOS\"\n      ]\n    }\n  }\n}"
- "{\n  \"WiFiAwareAllowedBundleIds\": {\n    \"8abf3391b96f30df5f2fe9e096e74d5aaefa0aab6028aee9e502a531f7974d95\": {\n      \"WiFiAwareServices\": {\n        \"a1eaa88a50819a7f3e4e553db26f7d4dc7071e720cd7c72e1eb0642129d2ac4e\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"ce327a4e9332a36cad31b802c6f4b43c95e68fc96310c4050af7e4e782e444ba\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"c2ab66e91657f462d69a74b48c08bd2d9a33b475a8c94e513f3f46fda228ddf3\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"b85a51aaa1db31e4f435918372de533ca86c261e3de08370ec412b310a622605\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"3ef06c4853f0b713d5a33e8bd7104ed3b1c267e1382d1bbcd45699c3699f1ab5\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"5b95df476faec2c0ccf3e364ae38b97ef076223d1d58cba92d7b3f6a3e002d05\": {\n          \"Subscribable\": {},\n          \"Publishable\": {}\n        },\n        \"fcbc46cbae42f895ef7016b08beb4d32f69e13968e98ce4858bd9747175a7298\": {\n          \"Subscribable\": {},\n          \"Publishable\": {}\n        },\n        \"9a4b4fad6db14e07a7f2094ecc23f9d602d479cf9e57decd9bcc2d7944229e4a\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"f9703d58510df734da1e22b8245e4921e4342b34a8987dbf46ea80799bd87814\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"f909642b2f89e7c4cec521c71e7be3321cab629a38c790831906ae41d1401365\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        }\n      }\n    },\n    \"5d4cb45fb15345e645ca02c3f261de74dea98e07476fd22de0667c526ed259f2\": {\n      \"WiFiAwareServices\": {\n        \"850c0a5efc33d9533bc2505061d89bae277bdbcc10bfdf9a06d418a278693c88\": {\n          \"Publishable\": {}\n        }\n      }\n    },\n    \"49a46caf53cf647ba8574768f9256e6e98755b4fab65066b57a605610a080645\": {\n      \"WiFiAwareServices\": {\n        \"8c107d8b2e76890dd9494ec21957cdc52030f547ea86ada7bd28b080da3fa17d\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        }\n      }\n    },\n    \"087903e79c3348a16d20459fc3f6aa3c3afbb1c8f28b6141982ba88b55ef1c52\": {\n      \"WiFiAwareServices\": {\n        \"234d83eda2fcde68a5fdabae1c207fba3db4d9db988ada79d6739945c1038881\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        },\n        \"eccc23119cd3abd56e565c9db128657dbbace002ed1cedb7d912335803b1cf0b\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        }\n      }\n    },\n    \"7f52ee37f2a570b519a3b40927291bc72e453ff72dfc9ee9bdf6bba4eb9a1645\": {\n      \"WiFiAwareServices\": {\n        \"850c0a5efc33d9533bc2505061d89bae277bdbcc10bfdf9a06d418a278693c88\": {\n          \"Subscribable\": {}\n        }\n      }\n    },\n    \"1f9ac2e36e18d48297918fd9cf02e7a36e6feb25399147a2206f071a480c84d4\": {\n      \"WiFiAwareServices\": {\n        \"8c107d8b2e76890dd9494ec21957cdc52030f547ea86ada7bd28b080da3fa17d\": {\n          \"Publishable\": {},\n          \"Subscribable\": {}\n        }\n      }\n    }\n  }\n}"
```
