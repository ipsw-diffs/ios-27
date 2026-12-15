## com.apple.driver.AppleSARService

> `com.apple.driver.AppleSARService`

```diff

-1597.0.0.0.0
-  __TEXT.__os_log: 0x25297
-  __TEXT.__const: 0x1286
-  __TEXT.__cstring: 0x200b6
-  __TEXT_EXEC.__text: 0xfc7d8
+1598.0.0.0.0
+  __TEXT.__os_log: 0x253c3
+  __TEXT.__const: 0x125e
+  __TEXT.__cstring: 0x2041d
+  __TEXT_EXEC.__text: 0xfcfd0
   __TEXT_EXEC.__auth_stubs: 0x730
   __DATA.__data: 0x133
   __DATA.__common: 0x11b8
   __DATA.__bss: 0xa8
   __DATA_CONST.__mod_init_func: 0xe8
   __DATA_CONST.__mod_term_func: 0xf0
-  __DATA_CONST.__const: 0xdec8
+  __DATA_CONST.__const: 0xe088
   __DATA_CONST.__kalloc_type: 0xd640
   __DATA_CONST.__kalloc_var: 0x280
   __DATA_CONST.__auth_got: 0x398
   __DATA_CONST.__got: 0xd0
   __DATA_CONST.__auth_ptr: 0x18
-  Functions: 1876
+  Functions: 1878
   Symbols:   0
-  CStrings:  2470
+  CStrings:  2493
 
CStrings:
+ "#D: %s::%s:%d: SensingCAInfo: angle=%s, fdDist=%s, pitch=%s, roll=%s, facing=%s, ir prox bucket=%s, ir prx occluded=%s"
+ "%s::%s:%d: Enqueueing Sensing CA snapshot: flushCount: %u, reason: %s, tx: %s, device_state: %s, sensing_state: %s, orientation: %s, ir_prox_status: %s, duration: %u"
+ "%s::%s:%d: Flushing Sensing CA (angle/fd): flushCount: %u, angle(neg/0/45/57/92/135/177/180/183): %u/%u/%u/%u/%u/%u/%u/%u/%u, fd_delta(gt100c/0-100c/0-100f/gt100f): %u/%u/%u/%u"
+ "%s::%s:%d: Flushing Sensing CA (pitch/roll/ir): flushCount: %u, pitch_delta(lt10b/w10b/w10a/gt10a): %u/%u/%u/%u, roll_delta(lt10b/w10b/w10a/gt10a): %u/%u/%u/%u, ue_facing_down: %u, ir_prox_data_bucket(0/1/2/3/4/5/6/7): %u/%u/%u/%u/%u/%u/%u/%u"
+ "%s::%s:%d: Flushing Sensing CA (state): flushCount: %u, reason: %s, duration: %u  tx: %s  device_state: %s, sensing_state: %s, orientation: %s, has_case: %s, ir_prox_status: %s"
+ "%s::%s:%d: Required sensing input is null, or tx is off"
+ "12111112122212121211112112112112112112112112112212111121121121211211211221111122222222222222222"
+ "Below Noise Floor"
+ "Body IR Proximity Occluded"
+ "Detecting Marginally"
+ "Noise Floor Level"
+ "Not Applicable"
+ "Not Occluded"
+ "Occluded"
+ "Occluded High Confidence"
+ "Occluded Low Confidence"
+ "Occluded Very Strong"
+ "Too Low"
+ "Very Weak Occlusion"
+ "intensity_cal_delta_below_noise_floor_s"
+ "intensity_cal_delta_detecting_marginally_s"
+ "intensity_cal_delta_noise_floor_level_s"
+ "intensity_cal_delta_occluded_high_confidence_s"
+ "intensity_cal_delta_occluded_low_confidence_s"
+ "intensity_cal_delta_occluded_very_strong_s"
+ "intensity_cal_delta_too_low_s"
+ "intensity_cal_delta_very_weak_occlusion_s"
+ "ir_prox_occluded"
- "#D: %s::%s:%d: SensingCAInfo: angle=%s, fdDist=%s, pitch=%s, roll=%s, facing=%s"
- "%s::%s:%d: Enqueueing Sensing CA snapshot: flushCount: %u, reason: %s, tx: %s, device_state: %s, sensing_state: %s, orientation: %s, duration: %u"
- "%s::%s:%d: Flushing Sensing CA:, reason: %s, duration: %u  tx: %s  device_state: %s, sensing_state: %s, orientation: %s, has_case: %s, angle(neg/0/45/57/92/135/177/180/183): %u/%u/%u/%u/%u/%u/%u/%u/%u, fd_delta(gt100c/0-100c/0-100f/gt100f): %u/%u/%u/%u, pitch_delta(lt10b/w10b/w10a/gt10a): %u/%u/%u/%u, roll_delta(lt10b/w10b/w10a/gt10a): %u/%u/%u/%u, ue_facing_down: %u"
- "%s::%s:%d: Required sensing input is null"
- "1211111212221212121111211211211211211211211211221211112112112121121121122111112222222222222"
```
