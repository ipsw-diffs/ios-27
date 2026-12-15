## DesktopServicesPriv

> `/System/Library/PrivateFrameworks/DesktopServicesPriv.framework/DesktopServicesPriv`

```diff

-1857.2.10.0.0
-  __TEXT.__text: 0x1acabc
-  __TEXT.__objc_methlist: 0x4bb4
-  __TEXT.__gcc_except_tab: 0x2a154
+1857.2.11.0.0
+  __TEXT.__text: 0x1aca7c
+  __TEXT.__objc_methlist: 0x4bdc
+  __TEXT.__gcc_except_tab: 0x2a080
   __TEXT.__const: 0x9150
-  __TEXT.__cstring: 0x7136
-  __TEXT.__oslogstring: 0x9440
+  __TEXT.__cstring: 0x7140
+  __TEXT.__oslogstring: 0x93a8
   __TEXT.__ustring: 0x24
-  __TEXT.__unwind_info: 0xcbf0
+  __TEXT.__unwind_info: 0xcbf8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_protolist: 0x90
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__weak_got: 0x10
-  __DATA_CONST.__objc_selrefs: 0x29b0
+  __DATA_CONST.__objc_selrefs: 0x29c0
   __DATA_CONST.__objc_protorefs: 0x38
   __DATA_CONST.__objc_superrefs: 0x1b8
   __DATA_CONST.__objc_arraydata: 0x88
-  __DATA_CONST.__got: 0xb70
+  __DATA_CONST.__got: 0xb68
   __AUTH_CONST.__const: 0x9958
-  __AUTH_CONST.__cfstring: 0x3ea0
-  __AUTH_CONST.__objc_const: 0x7400
+  __AUTH_CONST.__cfstring: 0x3ec0
+  __AUTH_CONST.__objc_const: 0x7410
   __AUTH_CONST.__weak_auth_got: 0x28
-  __AUTH_CONST.__objc_intobj: 0x120
+  __AUTH_CONST.__objc_intobj: 0x108
   __AUTH_CONST.__objc_dictobj: 0x28
   __AUTH_CONST.__objc_arrayobj: 0x30
   __AUTH_CONST.__auth_got: 0x1158

   - /usr/lib/libbsm.0.dylib
   - /usr/lib/libc++.1.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 8043
-  Symbols:   12992
-  CStrings:  1970
+  Functions: 8046
+  Symbols:   12995
+  CStrings:  1969
 
Symbols:
+ +[FIProviderDomain createTrash:forDomain:]
+ +[FIProviderDomain trashForDomainRoot:create:]
+ -[FIProviderDomain _setTrashURL:]
+ -[FIProviderDomain trashURL]
+ GCC_except_table1000
+ GCC_except_table1001
+ GCC_except_table1008
+ GCC_except_table1024
+ GCC_except_table1028
+ GCC_except_table1029
+ GCC_except_table1033
+ GCC_except_table1034
+ GCC_except_table1041
+ GCC_except_table1042
+ GCC_except_table1043
+ GCC_except_table1050
+ GCC_except_table1054
+ GCC_except_table1055
+ GCC_except_table1056
+ GCC_except_table1073
+ GCC_except_table1085
+ GCC_except_table1086
+ GCC_except_table1087
+ GCC_except_table1095
+ GCC_except_table1105
+ GCC_except_table1110
+ GCC_except_table1112
+ GCC_except_table1116
+ GCC_except_table1122
+ GCC_except_table1126
+ GCC_except_table1134
+ GCC_except_table1138
+ GCC_except_table1142
+ GCC_except_table1144
+ GCC_except_table1150
+ GCC_except_table1154
+ GCC_except_table1164
+ GCC_except_table1165
+ GCC_except_table1173
+ GCC_except_table1175
+ GCC_except_table1177
+ GCC_except_table1179
+ GCC_except_table1187
+ GCC_except_table1198
+ GCC_except_table1199
+ GCC_except_table1200
+ GCC_except_table1205
+ GCC_except_table1206
+ GCC_except_table1207
+ GCC_except_table1216
+ GCC_except_table1217
+ GCC_except_table1218
+ GCC_except_table1228
+ GCC_except_table1235
+ GCC_except_table1236
+ GCC_except_table1266
+ GCC_except_table303
+ GCC_except_table316
+ GCC_except_table347
+ GCC_except_table362
+ GCC_except_table363
+ GCC_except_table380
+ GCC_except_table386
+ GCC_except_table446
+ GCC_except_table534
+ GCC_except_table543
+ GCC_except_table544
+ GCC_except_table566
+ GCC_except_table569
+ GCC_except_table605
+ GCC_except_table640
+ GCC_except_table653
+ GCC_except_table661
+ GCC_except_table669
+ GCC_except_table670
+ GCC_except_table685
+ GCC_except_table701
+ GCC_except_table708
+ GCC_except_table728
+ GCC_except_table730
+ GCC_except_table764
+ GCC_except_table784
+ GCC_except_table792
+ GCC_except_table794
+ GCC_except_table799
+ GCC_except_table804
+ GCC_except_table808
+ GCC_except_table815
+ GCC_except_table822
+ GCC_except_table833
+ GCC_except_table858
+ GCC_except_table863
+ GCC_except_table887
+ GCC_except_table953
+ GCC_except_table954
+ GCC_except_table962
+ GCC_except_table968
+ GCC_except_table969
+ GCC_except_table983
+ GCC_except_table985
+ GCC_except_table991
+ GCC_except_table999
+ _OBJC_IVAR_$_FIProviderDomain._trashURL
+ __ZN10TCFURLInfo11GetuidToUseEv
+ __ZZ46+[FIProviderDomain trashForDomainRoot:create:]ENK3$_4clEv
+ __ZZNK5TNode9TrashPathEbEN3$_0D1Ev
+ ___block_descriptor_33_ea8_32c51_ZTSKZ38+[FIProviderDomain localStorageDomain]E3$_5_e5_v8?0l
+ ___copy_helper_block_ea8_32c51_ZTSKZ38+[FIProviderDomain localStorageDomain]E3$_5
- -[FIProviderDomain updateRootURLIfDetached]
- GCC_except_table1003
- GCC_except_table1004
- GCC_except_table1005
- GCC_except_table1011
- GCC_except_table1027
- GCC_except_table1031
- GCC_except_table1036
- GCC_except_table1037
- GCC_except_table1038
- GCC_except_table1046
- GCC_except_table1047
- GCC_except_table1048
- GCC_except_table1053
- GCC_except_table1063
- GCC_except_table1064
- GCC_except_table1065
- GCC_except_table1076
- GCC_except_table1092
- GCC_except_table1093
- GCC_except_table1094
- GCC_except_table1098
- GCC_except_table1108
- GCC_except_table1113
- GCC_except_table1118
- GCC_except_table1119
- GCC_except_table1125
- GCC_except_table1129
- GCC_except_table1137
- GCC_except_table1141
- GCC_except_table1147
- GCC_except_table1148
- GCC_except_table1153
- GCC_except_table1157
- GCC_except_table1167
- GCC_except_table1168
- GCC_except_table1176
- GCC_except_table1181
- GCC_except_table1182
- GCC_except_table1186
- GCC_except_table1190
- GCC_except_table1201
- GCC_except_table1202
- GCC_except_table1203
- GCC_except_table1212
- GCC_except_table1213
- GCC_except_table1214
- GCC_except_table1219
- GCC_except_table1220
- GCC_except_table1221
- GCC_except_table1231
- GCC_except_table1238
- GCC_except_table1242
- GCC_except_table1269
- GCC_except_table298
- GCC_except_table305
- GCC_except_table310
- GCC_except_table367
- GCC_except_table444
- GCC_except_table445
- GCC_except_table462
- GCC_except_table520
- GCC_except_table530
- GCC_except_table556
- GCC_except_table557
- GCC_except_table561
- GCC_except_table568
- GCC_except_table572
- GCC_except_table618
- GCC_except_table635
- GCC_except_table659
- GCC_except_table663
- GCC_except_table674
- GCC_except_table684
- GCC_except_table712
- GCC_except_table749
- GCC_except_table779
- GCC_except_table790
- GCC_except_table795
- GCC_except_table797
- GCC_except_table802
- GCC_except_table811
- GCC_except_table828
- GCC_except_table830
- GCC_except_table836
- GCC_except_table855
- GCC_except_table861
- GCC_except_table866
- GCC_except_table879
- GCC_except_table890
- GCC_except_table956
- GCC_except_table957
- GCC_except_table965
- GCC_except_table971
- GCC_except_table972
- GCC_except_table986
- GCC_except_table988
- GCC_except_table997
- _NSFilePosixPermissions
- _OBJC_IVAR_$_FIProviderDomain._cachedSyncsTrash
- __Z9objc_castI23FILocalAppContainerNodeU8__strongPU23objcproto12FIAppLibrary6FINodeEPT_T0_
- __ZNSt3__127__optional_move_assign_baseI7TStringLb0EECI2NS_24__optional_destruct_baseIS1_Lb0EEEIJU8__strongKP8NSStringEEENS_10in_place_tEDpOT_
- __ZZNK5TNode9TrashPathEbENK3$_2clEP8NSString
- ___block_descriptor_33_ea8_32c51_ZTSKZ38+[FIProviderDomain localStorageDomain]E3$_3_e5_v8?0l
- ___copy_helper_block_ea8_32c51_ZTSKZ38+[FIProviderDomain localStorageDomain]E3$_3
CStrings:
+ ".Trashes/%@"
+ "Failed to create the trash: %{public}@, error: %{public}@"
- "Failed to create trash for FP provider `%{public}@`, err: %{public}@: `%{public}@`"
- "NSFileManager could not %{public}s the provider trash: %{public}@ for url: %{public}@. Will use: %{public}@, error: %{public}@"
- "S"
```
