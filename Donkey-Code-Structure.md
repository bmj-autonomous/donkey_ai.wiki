# Table of Contents

*Testing TOC...*
* [Installation on RPi](#installation-on-rpi)
* 

1. The github repo is cloned to local. 
1. The repo package is installed `pip install setup.py`
    1. The setup.py has 
    1. An egg link is created ./anaconda3/lib/python3.6/site-packages/donkeycar.egg-link, pointing to the local git repo
    1. A CLI [entry point](#entry_points) is created at /bin/donkey = `execute_from_command_line()`; 
1. The createcar command is called

# Installation process
## Install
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
## donkey command

When calling 'donkey' at CLI, the /bin/donkey file is called;
~~~
#!/home/batman/anaconda3/bin/python
# EASY-INSTALL-ENTRY-SCRIPT: 'donkeycar','console_scripts','donkey'
__requires__ = 'donkeycar'
import re
import sys
from pkg_resources import load_entry_point

if __name__ == '__main__':
    sys.argv[0] = re.sub(r'(-script\.pyw?|\.exe)?$', '', sys.argv[0])
    sys.exit(
        load_entry_point('donkeycar', 'console_scripts', 'donkey')()
    )
~~~

Therefore, the defined mapping `donkeycar=donkeycar.management.base:execute_from_command_line` is loaded, and the `execute_from_command_line()' function is called. 

## Setup option: entry_points
From SO: The most popular kind of entry point is the "console_script" entry point, which points to a function that you want made available as a command-line tool to whoever installs your package. 

In this case, the function `execute_from_command_line()` is exposed to CLI by calling `donkey` with a command. (This links into the base.py?). 

~~~
~$ which donkey
/home/batman/anaconda3/bin/donkey
~~~

### Exposed commands 

The exposed args are all subclassed from `BaseCommand`, which is a CLI arg parser. 

~~~
    commands = {
            'createcar': CreateCar,
            'findcar': FindCar,
            'calibrate': CalibrateCar,
            'tubclean': TubManager,
            'tubhist': ShowHistogram,
            'tubplot': ShowPredictionPlots,
            'tubcheck': TubCheck,
            'makemovie': MakeMovie,
            'sim': Sim,
                }
~~~
#### FindCar command
No args. 
Run: 

~~~
        print('Looking up your computer IP address...')
        s = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
        s.connect(("8.8.8.8",80))
        ip = s.getsockname()[0] 
        print('Your IP address: %s ' %s.getsockname()[0])
        s.close()
        
        print("Finding your car's IP address...")
        cmd = "sudo nmap -sP " + ip + "/24 | awk '/^Nmap/{ip=$NF}/B8:27:EB/{print ip}'"
        print("Your car's ip address is:" )
        os.system(cmd)
~~~
#### CreateCar command

~~~
        parser = argparse.ArgumentParser(prog='createcar', usage='%(prog)s [options]')
        parser.add_argument('--path', default=None, help='path where to create car folder')
        parser.add_argument('--template', default=None, help='name of car template to use')
        parser.add_argument('--overwrite', action='store_true', help='should replace existing files')
~~~


#### ShowHistogram command
Produce a histogram of record type frequency in the given tub

#### ShowPredictionPlots command
Plot model predictions for angle and throttle against data from tubs.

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

