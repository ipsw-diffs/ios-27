## biomesyncd

> `/usr/libexec/biomesyncd`

### Sections with Same Size but Changed Content

- `__TEXT.__const`
- `__TEXT.__gcc_except_tab`
- `__DATA_CONST.__const`
- `__DATA_CONST.__objc_classlist`
- `__DATA_CONST.__objc_catlist`
- `__DATA_CONST.__objc_protolist`
- `__DATA_CONST.__objc_protorefs`
- `__DATA_CONST.__objc_superrefs`
- `__DATA_CONST.__objc_intobj`
- `__DATA_CONST.__objc_dictobj`
- `__DATA_CONST.__got`
- `__DATA.__objc_const`
- `__DATA.__objc_data`
- `__DATA.__data`

```diff

-259.5.0.0.0
-  __TEXT.__text: 0x4cbac
+259.7.0.1.0
+  __TEXT.__text: 0x4e84c
   __TEXT.__auth_stubs: 0xd10
-  __TEXT.__objc_stubs: 0x8ca0
-  __TEXT.__objc_methlist: 0x3d54
+  __TEXT.__objc_stubs: 0x8e40
+  __TEXT.__objc_methlist: 0x3de4
   __TEXT.__const: 0x1352
   __TEXT.__gcc_except_tab: 0x900
-  __TEXT.__objc_methname: 0xa949
-  __TEXT.__cstring: 0x5aad
+  __TEXT.__objc_methname: 0xac13
+  __TEXT.__cstring: 0x5e98
   __TEXT.__objc_classname: 0x7f2
-  __TEXT.__objc_methtype: 0x1759
-  __TEXT.__oslogstring: 0x6b29
-  __TEXT.__unwind_info: 0x1140
+  __TEXT.__objc_methtype: 0x17af
+  __TEXT.__oslogstring: 0x6e77
+  __TEXT.__unwind_info: 0x11a0
   __DATA_CONST.__const: 0x1148
-  __DATA_CONST.__cfstring: 0x4760
+  __DATA_CONST.__cfstring: 0x4820
   __DATA_CONST.__objc_classlist: 0x1c0
   __DATA_CONST.__objc_catlist: 0x20
   __DATA_CONST.__objc_protolist: 0xb0
   __DATA_CONST.__objc_imageinfo: 0x8
   __DATA_CONST.__objc_protorefs: 0x10
   __DATA_CONST.__objc_superrefs: 0x1a0
-  __DATA_CONST.__objc_arraydata: 0x5c0
-  __DATA_CONST.__objc_arrayobj: 0x8d0
+  __DATA_CONST.__objc_arraydata: 0x5d0
+  __DATA_CONST.__objc_arrayobj: 0x900
   __DATA_CONST.__objc_intobj: 0x2e8
   __DATA_CONST.__objc_dictobj: 0xa0
   __DATA_CONST.__linkguard: 0xe
   __DATA_CONST.__auth_got: 0x698
   __DATA_CONST.__got: 0x460
   __DATA.__objc_const: 0x7738
-  __DATA.__objc_selrefs: 0x29c8
+  __DATA.__objc_selrefs: 0x2a28
   __DATA.__objc_ivar: 0x3ec
   __DATA.__objc_data: 0x1180
   __DATA.__data: 0x840

   - /usr/lib/swift/libswiftXPC.dylib
   - /usr/lib/swift/libswift_Builtin_float.dylib
   - /usr/lib/swift/libswiftos.dylib
-  Functions: 1662
+  Functions: 1689
   Symbols:   358
-  CStrings:  3132
+  CStrings:  3168
 
CStrings:
+ "%@%@_"
+ "B40@0:8^d16@24@32"
+ "B48@0:8@16@24Q32^@40"
+ "B56@0:8@16@24@32@40@48"
+ "B56@0:8@16@24@32Q40^@48"
+ "DELETE FROM DevicePeer WHERE device_identifier IN (WITH newest(ids, last_sync_date) AS (SELECT ids_device_identifier, MAX(last_sync_date) FROM DevicePeer WHERE ids_device_identifier != '' GROUP BY ids_device_identifier) SELECT older.device_identifier FROM DevicePeer AS older JOIN newest ON newest.ids = older.ids_device_identifier WHERE older.me IS NOT 1 AND older.last_sync_date < newest.last_sync_date) AND device_identifier NOT IN (SELECT site FROM CRDTLocation WHERE state != ?)"
+ "DELETE FROM Metadata WHERE substr(key, 1, ?) = ?"
+ "Failed to delete device peer %@: %@"
+ "Failed to delete superseded device peers: %@"
+ "SELECT * FROM DevicePeer WHERE device_identifier NOT IN (WITH newest(ids, last_sync_date) AS (SELECT ids_device_identifier, MAX(last_sync_date) FROM DevicePeer WHERE ids_device_identifier != '' GROUP BY ids_device_identifier) SELECT older.device_identifier FROM DevicePeer AS older JOIN newest ON newest.ids = older.ids_device_identifier WHERE older.me IS NOT 1 AND older.last_sync_date < newest.last_sync_date)"
+ "SELECT value FROM Metadata WHERE key = ?"
+ "anySyncStreamHoldsFutureDatedEventsInStreamConfigurations:account:"
+ "anySyncStreamIsFrozenAndRecoveredForSiteIdentifier:primaryDatabase:accountDatabase:account:streamConfigurations:"
+ "could not open a transaction to remove retired and superseded device peers"
+ "deleteSupersededRemotePeersWithoutLocationsOtherThanState:"
+ "deleteSyncDevicePeerWithIdentifier:"
+ "deleted %d superseded device peers that hold no data"
+ "deleted location %@ was already handled, but earlier locations of its site are not deleted; deleting them"
+ "failed to read the device peers that are not superseded: %@"
+ "failed to read the locations of site %@ in stream %{public}@: %@"
+ "failed to read the retired local site identifiers: %@"
+ "failed to read the sites of locations not in state %ld: %@"
+ "failed to remove the highest posted timestamps of site %@: %@"
+ "hasLocationForSiteIdentifier:inStream:atOrBeforeDay:withStateOtherThan:error:"
+ "hasLocationForSiteIdentifier:inStream:withStateOtherThan:error:"
+ "hasSavedHighestDeletedLocationRecordsForSiteIdentifier:streamConfigurations:"
+ "not rotating the local device identifier: stream %{public}@ cannot be read"
+ "peersExceptSupersededRemotePeers"
+ "readNewestEventTimestamp:forStreamConfiguration:account:"
+ "remotePeers"
+ "removeHighestPostedEventTimestampsForSiteIdentifier:"
+ "removeRetiredAndSupersededPeersForStreamConfigurations:shouldContinue:"
+ "removeRetiredLocalSiteIdentifiers:"
+ "removed %lu retired local site identifiers that hold no data"
+ "rolling back removing retired and superseded device peers"
+ "rotateLocalDeviceIdentifierIfFrozenAndEveryStreamRecovered:primaryDatabase:accountDatabase:account:streamConfigurations:"
+ "shouldRotateLocalDeviceIdentifierForPeerStatusTracker:primaryDatabase:accountDatabase:account:streamConfigurations:"
+ "siteIdentifiersOfLocationsWithStateOtherThan:"
+ "state != ?"
+ "syncsInPrimaryDatabase:"
+ "unable to record deleted location %@"
- "anySyncStreamHoldsFutureDatedEventsInStreamConfigurations:"
- "anySyncStreamIsFrozenForSiteIdentifier:database:streamConfigurations:"
- "newestEventTimestampForStreamConfiguration:"
- "rotateLocalDeviceIdentifierIfFrozenAndEveryStreamRecovered:database:streamConfigurations:"
- "shouldRotateLocalDeviceIdentifierForPeerStatusTracker:database:streamConfigurations:"
```
