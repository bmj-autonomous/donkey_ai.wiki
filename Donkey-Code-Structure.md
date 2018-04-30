# Installation on RPi

After setup and pull of the repo, the package is installed;
~~~
pip install -e donkeycar
~~~
The flag -e: Install a local project in "editable" mode. 

Alternatively, 
~~~
python setup.py install
~~~

Does the same, except with no pip environment tracking. 

A selected subset of configuration options in setup.py;

~~~
car_templates=['templates/*']
web_controller_html = package_files('donkeycar/parts/web_controller/templates', 'donkeycar/')
extra_files = car_templates + web_controller_html

setup(name='donkeycar',

    license='MIT',

    entry_points={'console_scripts': ['donkey=donkeycar.management.base:execute_from_command_line',],},

    install_requires=['numpy', 'pillow','docopt','tornado','requests','keras','h5py','python-socketio',
                                    'flask','eventlet','moviepy','pandas',],
    extras_require={'pi': [
                        'picamera',
                        'Adafruit_PCA9685',
                        ]},

    package_data={'donkeycar': extra_files,},

    include_package_data=True,

    packages=find_packages(exclude=(['tests', 'docs', 'site', 'env'])),
)
~~~

## `entry_points`

The most popular kind of entry point is the "console_script" entry point, which points to a function that you want made available as a command-line tool to whoever installs your package. This goes into your setup.py like:

## extra_files
These template files are copied into the target directory;
* `config_defaults.py` - Settings for i.e. Image res, Loop frequency, Paths, PWM settings
* `donkey2.py` - Functions `drive`, `train`. 
* `square.py` - Functions `drive`, `train`. Alternate? Web controller? Delete this???
* `time_stack.py` - Functions `drive`, `train`. Alternate? Delete this???
* `tk1.py` - Script to drive a donkey car using a webserver hosted on the vehicle. ? 


