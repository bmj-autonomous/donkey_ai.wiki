
## Setup option: package_data  with extra_files entry
These files are passed into setup. 

Template files are copied into the target directory;
* `config_defaults.py` - Settings for i.e. Image res, Loop frequency, Paths, PWM settings
* `donkey2.py` - Functions `drive`, `train`. 
* `square.py` - Functions `drive`, `train`. Alternate? Web controller? Delete this???
* `time_stack.py` - Functions `drive`, `train`. Alternate? Delete this???
* `tk1.py` - Script to drive a donkey car using a webserver hosted on the vehicle. ? 

## Setup option: extras_require

## Setup option: excluded
`exclude=(['tests', 'docs', 'site', 'env'])`