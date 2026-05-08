# COAWST---add-current-feedback

Add current feedback for the ROMS-WRF coupling in COAWST 3.8.

Referring to the discussion between kyle-hinson and jcwarner-usgs (https://github.com/DOI-USGS/COAWST/issues/213), the overall approach is similar to passing SST, and some of the necessary framework is already in place and can be enabled. Below is a brief description of the addition process:

1. COAWST/Master/mct\_roms\_wrf.h – This file is used for transferring data between the ocean and atmosphere. Here, new ocean variables UOCN and VOCN are defined, assigned values, and then passed to WRF.
2. COAWST/WRF/Registry/Registry.EM\_COMMON – This file is used to register new atmospheric variables. However, as noted by Warner, UOCN and VOCN already exist, so no new registration is needed.
3. COAWST/WRF/frame/atm\_coupler.F – This file allows WRF to receive UOCN and VOCN from the coupler.
4. COAWST/WRF/phys/module\_sf\_sfclay.F – This file is used to call the MM5 scheme. If the flux scheme is changed in the future, this is where the modification would be made. Minor adjustments have been made here to ensure that future changes to the scheme do not affect the current current feedback.
5. COAWST/WRF/phys/module\_surface\_driver.F – This file is used to compute wind stress. Here, UOCN and VOCN are subtracted, and the corresponding code is already in place.

You can quickly locate my modifications by searching for 'txy'.

