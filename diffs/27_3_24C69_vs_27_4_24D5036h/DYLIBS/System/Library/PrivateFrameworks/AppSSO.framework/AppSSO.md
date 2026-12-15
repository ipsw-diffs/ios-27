## AppSSO

> `/System/Library/PrivateFrameworks/AppSSO.framework/AppSSO`

```diff

-643.60.14.0.0
-  __TEXT.__text: 0x2c6a8
-  __TEXT.__objc_methlist: 0x1c9c
-  __TEXT.__const: 0x160
-  __TEXT.__gcc_except_tab: 0x19b0
-  __TEXT.__oslogstring: 0x4da1
-  __TEXT.__cstring: 0x3960
+643.80.6.0.0
+  __TEXT.__text: 0x2dd54
+  __TEXT.__objc_methlist: 0x1cec
+  __TEXT.__const: 0x1b8
+  __TEXT.__gcc_except_tab: 0x18d0
+  __TEXT.__oslogstring: 0x524f
+  __TEXT.__cstring: 0x3b7f
   __TEXT.__dlopen_cstrs: 0x6dc
-  __TEXT.__unwind_info: 0xe70
+  __TEXT.__unwind_info: 0xec8
   __TEXT.__objc_stubs: 0x0
   __TEXT.__auth_stubs: 0x0
   __TEXT.__objc_classname: 0x0

   __DATA_CONST.__objc_classlist: 0xc0
   __DATA_CONST.__objc_protolist: 0x90
   __DATA_CONST.__objc_imageinfo: 0x8
-  __DATA_CONST.__objc_selrefs: 0x1358
+  __DATA_CONST.__objc_selrefs: 0x13d8
   __DATA_CONST.__objc_protorefs: 0x30
   __DATA_CONST.__objc_superrefs: 0x88
   __DATA_CONST.__objc_arraydata: 0x28
-  __DATA_CONST.__got: 0x240
+  __DATA_CONST.__got: 0x258
   __AUTH_CONST.__const: 0x3e0
-  __AUTH_CONST.__cfstring: 0x13c0
+  __AUTH_CONST.__cfstring: 0x1560
   __AUTH_CONST.__objc_const: 0x4950
   __AUTH_CONST.__objc_intobj: 0x60
   __AUTH_CONST.__objc_arrayobj: 0x18

   - /System/Library/PrivateFrameworks/SoftLinking.framework/SoftLinking
   - /usr/lib/libSystem.B.dylib
   - /usr/lib/libobjc.A.dylib
-  Functions: 1077
-  Symbols:   1501
-  CStrings:  745
+  Functions: 1105
+  Symbols:   1535
+  CStrings:  777
 
Symbols:
+ +[SODDMConfigurationHost _prepareConfigurationDataVaultAtPath:attributes:discardUntrustedContents:error:]
+ +[SODDMConfigurationHost _prepareUserWritableConfigurationDataVaultAtPath:error:]
+ +[SODDMConfigurationHost _prepareUserWritableConfigurationDataVaultNamed:inDirectory:path:error:]
+ +[SODDMConfigurationHost _sealPinnedConfigurationDirectory:named:inDirectory:path:error:]
+ +[SODDMConfigurationHost _setAsideUntrustedConfigurationDataVaultNamed:inDirectory:]
+ -[SODDMConfigurationHost _isSystemConfigurationDirectory:]
+ _NSLocalizedDescriptionKey
+ _NSPOSIXErrorDomain
+ _OBJC_CLASS_$_NSUUID
+ _SODirectoryDescriptorIsDataVault
+ _SOPOSIXError
+ _SOPurgeDirectoryContents
+ _SORemoveDirectoryEntry
+ _SOSetEntryAttributes
+ _SOUnlockEntry
+ __OBJC_$_CLASS_METHODS_SODDMConfigurationHost
+ _close
+ _closedir
+ _fcntl
+ _fdopendir
+ _fgetxattr
+ _fsetattrlist
+ _fstat
+ _fstatat
+ _mkdirat
+ _open
+ _openat
+ _readdir
+ _readlinkat
+ _renameat
+ _setattrlistat
+ _snprintf
+ _strlen
+ _unlinkat
CStrings:
+ "%s/%s"
+ "+[SODDMConfigurationHost _prepareConfigurationDataVaultAtPath:attributes:discardUntrustedContents:error:]"
+ "."
+ ".."
+ ".untrusted-%@"
+ "/"
+ "com.apple.rootless"
+ "configuration directory changed before it could be sealed"
+ "configuration directory changed while it was being sealed"
+ "configuration directory exists without data-vault protection; discarding its contents before sealing: %{public}@"
+ "configuration directory is nested too deeply to purge"
+ "configuration directory is not a plain directory owned by the current user; not sealing it: %{public}@"
+ "configuration directory path is not a directory; removing it: %{public}@"
+ "configuration directory path is not absolute"
+ "configuration directory path is not absolute: %{public}@"
+ "configuration directory was replaced while it was being sealed: %{public}@"
+ "failed to check %@: %s"
+ "failed to check the configuration directory at %{public}@: %{public}s"
+ "failed to create %@: %s"
+ "failed to create configuration directory at %{public}@: %{public}s"
+ "failed to create the parent of the configuration directory at %{public}@: %{public}@"
+ "failed to empty the new configuration data vault"
+ "failed to empty the new data vault at %{public}@"
+ "failed to move an unemptied configuration data vault aside: %{public}s"
+ "failed to open %@: %s"
+ "failed to open a configuration directory to purge it: %{public}s"
+ "failed to open the parent of the configuration directory without following a symlink: %{public}@: %{public}s"
+ "failed to remove %{public}s from a configuration directory: %{public}s"
+ "failed to remove the untrusted configuration directory"
+ "failed to resolve the configuration directory to seal it"
+ "failed to resolve the configuration directory to seal it: %{public}@"
+ "refusing to follow a symlink that is not owned by root: %{public}s"
```
