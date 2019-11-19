# Frequently Asked Questions 


###  How to turn on dump fields from model components 

Dump fields are netcdf files written out from each model cap. To turn on dump fields, 
in the nems.configure file (in the NEMS regression test system this is copied from the [parm/nems.configure.med_atm_ocn_ice.IN](https://github.com/NOAA-EMC/DATM-MOM6-CICE5/blob/develop/parm/nems.configure.med_atm_ocn_ice.IN) or [parm/nems.configure.medcold_atm_ocn_ice.IN](https://github.com/NOAA-EMC/DATM-MOM6-CICE5/blob/develop/parm/nems.configure.medcold_atm_ocn_ice.IN) input files), set 

`DumpFields = true`

for each component that you wish to have dump fields from. The dump fields will be written in your run directory. 

### How to turn on/off ESMF PET Logs

In model_configure file (in the NEMS regression test this is the [parm/model_configure.IN](https://github.com/NOAA-EMC/DATM-MOM6-CICE5/blob/develop/parm/model_configure.IN) file), set the print_esmf field to true to turn on or false to turn off: 

`print_esmf:              .false.`


### Turning on debug in compilation

If you want to turn on debug/traceback options, for each of the components: 

For NEMS: 
In conf/configure.fv3.{machine} in the FLAGS section set: 

`DEBUG = Y`


For CICE: 
In CICE/bld/Macros.Linux.NEMS.$MACHINE_ID update the FFLAGS. 

For MOM6: 
In MOM6/src/mkmf/templates/{$MACHINE_ID}-intel.mk in the FLAGS section set: 

`DEBUG = Y`


