********Commits needed to have a working ROM********

-- external/tinyalsa  
475de7f Add a function to disambiguate duplicate control names  

-- frameworks/base  
6986871c413 inputservice: Allow disabling the usage of cursor layers.  

-- hardware/intel/common/libmix  
3e2ebcc intel: videodecoder: KK blobs don't support clr_type  

-- hardware/intel/common/omx-components  
e2dee7e Revert "Workaround: don't align video output frame height with 32 lines."  

-- hardware/intel/img/psb_headers  
8ca02ac intel: libmediaparser: cleanup vbp_loader.h  
828da2b Allow merrifield to include vbp_loader.h header  
1fce14a intel: libmediaparser: Add support for mixvbp KK blobs  

-- hardware/intel/img/psb_video  
2a3ef34 intel: psb_video: cleanup defines  
96757c2 intel: psb_video: merrifield compilation fixes  
8f3b26e intel: psb_video: Add support for mixvbp KK blobs  

********Extra commits from my ROM********

-- frameworks/base  
a1cee9bdb68 Secure and cleanup signature spoofing permission  
1ef4110e20f Add signature Spoofing permission