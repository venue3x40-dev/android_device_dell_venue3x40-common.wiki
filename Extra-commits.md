    *: houdini patches from android-x86
    **: microG support

    --- external/tinyalsa
    4490fec Add a function to disambiguate duplicate control names

    --- frameworks/av
    83115af camera: do not call set_preview with null native window pointer

    --- frameworks/base
    c5fb809 keyguard: rotate lock screen when orientation is locked
    **99aa9d3 Add signature Spoofing permission
    *c1c860f Merge remote-tracking branch 'cm/stable/cm-13.0-ZNH5Y' into stable/cm-13.0-ZNH5Y
    *7458951 Do no use native bridge when dataDir is null.
    *937bef6 houdini: match package name by patterns
    *1440c2a Fix the memory leak bug introduced by PRC compatibility feature
    *62cd9a8 Fix KW issues on PRC compatibility
    *6235ec6 Reduce the overhead of the PRC compatibility package feature during system bootup
    *a836140 Create mixins configuration for app compatibility enhancement feature
    *05bd937 Enable the PRC compatibility package feature for PRC market
    *e896508 framework: Enable houdini to Support the apps which put all libs under assets dir.
    9c1a863 inputservice: Allow disabling the usage of cursor layers.

    --- frameworks/opt/telephony
    205d814 Fix LTE attach issue due to wrong initial attach profile.
    4e3d5b2 Revert "Fix LTE attach issue due to wrong initial attach profile."

    --- hardware/intel/common/libmix
    783e980 intel: videodecoder: Add support for mixvbp KK blobs

    --- hardware/intel/common/libva
    607f18a intel: av: Add support for mixvbp KK blobs

    --- hardware/intel/common/libwsbm
    43ed174 intel: libwsbm: Add support for mixvbp KK blobs

    --- hardware/intel/common/omx-components
    8c92694 omx-component: fix video corruption

    --- hardware/intel/img/hwcomposer
    2af9e16 intel: hwcomposer: Add support for mixvbp KK blobs

    --- hardware/intel/img/psb_headers
    c37bace intel: libmediaparser: enable merrifield and clovertrail platforms
    b553f93 intel: libmediaparser: Add support for mixvbp KK blobs

    --- hardware/intel/img/psb_video
    cc4041a intel: psb_video: merrifield compilation fixes
    133fce1 intel: psb_video: Add support for mixvbp KK blobs
    0465a40 Encode: correctly handle VAConfig attributes on medfield/CTP
    679cd84 Fix video encoding on clovertrail
    450eeb3 Add clovertrail support (based on the tree at 686e11709b57bc57ee94c3166f187fec959fd43b)
    e6d79d0 Cleanup pvr_drv_video makefile

    --- packages/apps/SetupWizard
    d441b66 GmsAccount: If there's no network and FRP isn't enforcing, skip GMS

    --- system/core
    *a0a1b14 Revert "Allow native bridge to work without a code cache"
    *62ca4fe Create mixins configuration for app compatibility enhancement feature
    *b37cd34 Allow native bridge to work without a code cache
    *7b81dda core: Enable houdini to Support the apps which put all libs under assets dir.