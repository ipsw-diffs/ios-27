## libNFC_Comet.dylib

> `/usr/lib/libNFC_Comet.dylib`

```diff

-372.6.0.0.0
-  __TEXT.__text: 0xd5e00
+373.2.1.0.0
+  __TEXT.__text: 0xd68e0
   __TEXT.__const: 0xaa0
-  __TEXT.__cstring: 0x41ad3
+  __TEXT.__cstring: 0x42a1e
   __TEXT.__unwind_info: 0x1390
   __TEXT.__auth_stubs: 0x0
   __DATA_CONST.__const: 0x230

   __DATA_DIRTY.__bss: 0x27
   - /usr/lib/libNFC_HAL.dylib
   - /usr/lib/libSystem.B.dylib
-  Functions: 1966
+  Functions: 1967
   Symbols:   199
-  CStrings:  6258
+  CStrings:  6301
 
CStrings:
+ "MW Version NFC5.1_R5.34"
+ "phFriNfc_Desfire_Process: Invalid Response length received: PH_FRINFC_NDEFMAP_DESF_STATE_READ_BIN"
+ "phFriNfc_Desfire_Process: Invalid Response length received: PH_FRINFC_NDEFMAP_DESF_STATE_SELECT_FILE"
+ "phFriNfc_Desfire_Process: Invalid Response length received: PH_FRINFC_NDEFMAP_DESF_STATE_UPDATE_BIN_BEGIN"
+ "phFriNfc_Desfire_Process: Invalid Response length received: PH_FRINFC_NDEFMAP_DESF_STATE_UPDATE_BIN_END"
+ "phFriNfc_Desfire_Process: Invalid Response length received: PH_FRINFC_NDEFMAP_DESF_STATE_UPDATE_BIN_READ_ONLY"
+ "phFriNfc_Desfire_Update_SmartTagCapContainer: Invalid Maximum C-APDU data size or Maximum R-APDU data size in CC file."
+ "phFriNfc_Felica_HChkAttrBlkForWrOp: Invalid Nbw value in Attribute Info Block"
+ "phFriNfc_Felica_HSetTransceiveForRead: Invalid Nbr value in Attribute Info Block"
+ "phFriNfc_Felica_HSetTransceiveForRead: Invalid Nbr value in Attribute Info Block and clamped to maximum value"
+ "phFriNfc_Felica_HUpdateData: Invalid Nbw value in Attribute Info Block and clamped to maximum allowed value"
+ "phFriNfc_Felica_Process: Invalid Manufacturer ID received: PH_NFCFRI_NDEFMAP_FELI_STATE_ATTR_BLK_WR_BEGIN"
+ "phFriNfc_Felica_Process: Invalid Manufacturer ID received: PH_NFCFRI_NDEFMAP_FELI_STATE_ATTR_BLK_WR_END"
+ "phFriNfc_Felica_Process: Invalid Manufacturer ID received: PH_NFCFRI_NDEFMAP_FELI_STATE_RD_ATTR"
+ "phFriNfc_Felica_Process: Invalid Manufacturer ID received: PH_NFCFRI_NDEFMAP_FELI_STATE_RD_BLOCK"
+ "phFriNfc_Felica_Process: Invalid Manufacturer ID received: PH_NFCFRI_NDEFMAP_FELI_STATE_WR_ATTR_RDONLY"
+ "phFriNfc_Felica_Process: Invalid Manufacturer ID received: PH_NFCFRI_NDEFMAP_FELI_STATE_WR_BLOCK"
+ "phFriNfc_Felica_Process: Invalid Response length received: PH_NFCFRI_NDEFMAP_FELI_STATE_RD_BLOCK"
+ "phFriNfc_Felica_Process: Invalid Status byte or Response length received: PH_NFCFRI_NDEFMAP_FELI_STATE_ATTR_BLK_WR_BEGIN"
+ "phFriNfc_Felica_Process: Invalid Status byte or Response length received: PH_NFCFRI_NDEFMAP_FELI_STATE_ATTR_BLK_WR_END"
+ "phFriNfc_Felica_Process: Invalid Status byte or Response length received: PH_NFCFRI_NDEFMAP_FELI_STATE_RD_ATTR"
+ "phFriNfc_Felica_Process: Invalid Status byte or Response length received: PH_NFCFRI_NDEFMAP_FELI_STATE_WR_ATTR_RDONLY"
+ "phFriNfc_Felica_Process: Invalid Status byte or Response length received: PH_NFCFRI_NDEFMAP_FELI_STATE_WR_BLOCK"
+ "phFriNfc_MfUL_H_CopyRdBytes:ReadBuf overflow prevented (16-byte copy)"
+ "phFriNfc_MfUL_H_CopyRdBytes:ReadBuf overflow prevented (lock/reserved copy)"
+ "phFriNfc_MfUL_H_CpDataToUserBuf:ReadBuf overflow prevented (BytesRemainLinTLV copy)"
+ "phFriNfc_MfUL_H_CpDataToUserBuf:ReadBuf overflow prevented (dwApduBufferSize copy)"
+ "phFriNfc_MfUL_H_findNDEFTLV:Incorrect Lock control TLV length"
+ "phFriNfc_MfUL_H_findNDEFTLV:Incorrect Memory control TLV length"
+ "phFriNfc_MfUL_H_findNDEFTLV:Parse index going out of bounds than the read length"
+ "phFriNfc_T5T_H_ProcessDynamicRdNdef: Invalid Context received"
+ "phFriNfc_T5T_H_ProcessDynamicRdNdef: Invalid response length received"
+ "phFriNfc_T5T_H_ProcessDynamicRdNdef: Invalid status or response length received"
+ "phFriNfc_T5T_H_ProcessRdOnlyNdef: Mismatch in expected and received length: PH_FRINFC_MAP_RD_BLK_ZERO"
+ "phFriNfc_T5T_H_ProcessRdOnlyNdef: Mismatch in expected and received length: PH_FRINFC_MAP_WR_BLK_ZERO"
+ "phFriNfc_T5T_H_ProcessWriteNdef: Mismatch in expected and received length"
+ "phFriNfc_T5T_H_ProcessWriteNdef: Write index exceeds buffer size"
+ "phFriNfc_T5T_Process: Invalid response length received"
+ "phFriNfc_T5T_Process: Mismatch in expected and received length: PH_FRINFC_NDEFMAP_STATE_CHECK_NDEF"
+ "phFriNfc_T5T_Process: Mismatch in expected and received length: PH_FRINFC_NDEFMAP_STATE_READ_NDEF"
+ "phFriNfc_Tpz_H_GetLockBytesInfo: Lock control tlv count exceeds the limit"
+ "phFriNfc_Tpz_H_GetMemBytesInfo: Memory control tlv count exceeds the limit"
+ "phLibNfc_PrepareTransceiveCb: Response length exceeds destination buffer capacity"
+ "phLibNfc_RequestMoreInfo : RID Sequence Dropped due to ongoing SM operation (discovery/stop or pending host command)"
+ "procSplitTlv:Incorrect Lock control TLV length"
+ "procSplitTlv:Incorrect Memory control TLV length"
- "MW Version NFC5.1_R5.32"
- "phLibNfc_DeActvNtfRegister_Resp_Cb: State transition target state is "
- "phLibNfc_RequestMoreInfo : RID Sequence Dropped due to ongoing Discovery Sequence"
```
