    <?xml version="1.0" encoding="UTF-8"?>
    <manifest>

    <!-- Modified projects -->

      <remove-project name="CyanogenMod/android_external_tinyalsa" />
      <project path="external/tinyalsa" name="venue3x40-dev/android_external_tinyalsa" remote="github" revision="stable/cm-13.0-ZNH5Y" />

      <remove-project name="CyanogenMod/android_frameworks_av" />
      <project path="frameworks/av" name="venue3x40-dev/android_frameworks_av" remote="github" revision="stable/cm-13.0-ZNH5Y" />

      <remove-project name="CyanogenMod/android_frameworks_base" />
      <project path="frameworks/base" name="santos10-dev/android_frameworks_base" remote="github" revision="stable/cm-13.0-ZNH5Y" />

      <remove-project name="CyanogenMod/android_frameworks_opt_telephony" />
      <project path="frameworks/opt/telephony" name="venue3x40-dev/android_frameworks_opt_telephony" remote="github" revision="stable/cm-13.0-ZNH5Y" />

      <remove-project name="CyanogenMod/android_hardware_intel_common_libmix" />
      <project path="hardware/intel/common/libmix" name="santos10-dev/android_hardware_intel_common_libmix" remote="github" revision="stable/cm-13.0-ZNH5Y" />

      <remove-project name="CyanogenMod/android_hardware_intel_common_libva" />
      <project path="hardware/intel/common/libva" name="santos10-dev/android_hardware_intel_common_libva" remote="github" revision="stable/cm-13.0-ZNH5Y" />

      <remove-project name="CyanogenMod/android_hardware_intel_common_libwsbm" />
      <project path="hardware/intel/common/libwsbm" name="santos10-dev/android_hardware_intel_common_libwsbm" remote="github" revision="stable/cm-13.0-ZNH5Y" />

      <remove-project name="CyanogenMod/android_hardware_intel_common_omx-components" />
      <project path="hardware/intel/common/omx-components" name="santos10-dev/android_hardware_intel_common_omx-components" remote="github" revision="stable/cm-13.0-ZNH5Y" />

      <remove-project name="CyanogenMod/android_hardware_intel_img_hwcomposer" />
      <project path="hardware/intel/img/hwcomposer" name="venue3x40-dev/android_hardware_intel_img_hwcomposer" remote="github" revision="stable/cm-13.0-ZNH5Y" />

      <remove-project name="CyanogenMod/android_hardware_intel_img_psb_headers" />
      <project path="hardware/intel/img/psb_headers" name="santos10-dev/android_hardware_intel_img_psb_headers" remote="github" revision="stable/cm-13.0-ZNH5Y" />

      <remove-project name="CyanogenMod/android_hardware_intel_img_psb_video" />
      <project path="hardware/intel/img/psb_video" name="santos10-dev/android_hardware_intel_img_psb_video" remote="github" revision="stable/cm-13.0-ZNH5Y" />

      <remove-project name="CyanogenMod/android_packages_apps_SetupWizard" />
      <project path="packages/apps/SetupWizard" name="santos10-dev/android_packages_apps_SetupWizard" remote="github" revision="stable/cm-13.0-ZNH5Y" />

      <remove-project name="CyanogenMod/android_system_core" />
      <project path="system/core" name="santos10-dev/android_system_core" remote="github" revision="stable/cm-13.0-ZNH5Y" />

    <!-- Dependencies -->

      <project path="external/stlport" name="CyanogenMod/android_external_stlport" remote="github" revision="stable/cm-13.0-ZNH5Y" />

    <!-- Device projects -->

      <project path="device/dell/venue3x40-common" name="venue3x40-dev/android_device_dell_venue3x40-common" remote="github" revision="cm-13.0" />
      <project path="device/dell/venue3740lte" name="venue3x40-dev/android_device_dell_venue3740lte" remote="github" revision="cm-13.0" />

      <project path="kernel/dell/venue3x40" name="venue3x40-dev/android_kernel_dell_venue3x40" remote="github" revision="cm-13.0" />

      <project path="vendor/dell/venue3x40-common" name="venue3x40-dev/proprietary_vendor_dell_venue3x40-common" remote="github" revision="cm-13.0" />

    </manifest>