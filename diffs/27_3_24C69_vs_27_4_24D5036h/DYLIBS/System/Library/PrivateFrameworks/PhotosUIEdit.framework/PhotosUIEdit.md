## PhotosUIEdit

> `/System/Library/PrivateFrameworks/PhotosUIEdit.framework/PhotosUIEdit`

```diff

-922.0.105.0.0
-  __TEXT.__text: 0xe8e7c
+930.0.120.0.0
+  __TEXT.__text: 0xe8e68
   __TEXT.__objc_methlist: 0x4ab4
   __TEXT.__const: 0x79a4
   __TEXT.__dlopen_cstrs: 0x58

   __TEXT.__swift5_reflstr: 0x2a0d
   __TEXT.__swift5_builtin: 0x154
   __TEXT.__swift5_assocty: 0x6b0
-  __TEXT.__cstring: 0x6537
+  __TEXT.__cstring: 0x6534
   __TEXT.__swift5_capture: 0x120c
   __TEXT.__oslogstring: 0x4bf7
   __TEXT.__swift5_proto: 0x268
Symbols:
+ +[PEEditAIToolCompletedEventBuilder sendEventForCleanupTool:requestDuration:result:guardrailReasons:generativeModel:interactionMode:interactionModeSelection:modelResolution:]
+ +[PEEditAIToolCompletedEventBuilder sendEventForTool:requestDuration:result:guardrailReasons:sourceTab:interactionCount:generativeModel:interactionMode:interactionModeSelection:modelResolution:]
- +[PEEditAIToolCompletedEventBuilder sendEventForCleanupTool:requestDuration:result:guardrailReasons:generativeModel:interactionMode:userSelectedInteractionMode:modelResolution:]
- +[PEEditAIToolCompletedEventBuilder sendEventForTool:requestDuration:result:guardrailReasons:sourceTab:interactionCount:generativeModel:interactionMode:userSelectedInteractionMode:modelResolution:]
Functions:
~ +[PEEditAIToolCompletedEventBuilder sendEventForTool:requestDuration:result:guardrailReasons:generativeModel:] : 56 -> 52
~ +[PEEditAIToolCompletedEventBuilder sendEventForTool:requestDuration:result:guardrailReasons:sourceTab:generativeModel:] : 52 -> 48
~ +[PEEditAIToolCompletedEventBuilder sendEventForTool:requestDuration:result:guardrailReasons:interactionCount:generativeModel:] : 56 -> 52
~ +[PEEditAIToolCompletedEventBuilder sendEventForCleanupTool:requestDuration:result:guardrailReasons:generativeModel:interactionMode:userSelectedInteractionMode:modelResolution:] -> +[PEEditAIToolCompletedEventBuilder sendEventForCleanupTool:requestDuration:result:guardrailReasons:generativeModel:interactionMode:interactionModeSelection:modelResolution:] : 64 -> 60
~ +[PEEditAIToolCompletedEventBuilder sendEventForTool:requestDuration:result:guardrailReasons:sourceTab:interactionCount:generativeModel:interactionMode:userSelectedInteractionMode:modelResolution:] -> +[PEEditAIToolCompletedEventBuilder sendEventForTool:requestDuration:result:guardrailReasons:sourceTab:interactionCount:generativeModel:interactionMode:interactionModeSelection:modelResolution:] : 748 -> 744
CStrings:
+ "interactionModeSelection"
- "userSelectedInteractionMode"
```
