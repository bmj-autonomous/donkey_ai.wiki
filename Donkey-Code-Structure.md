# Table of Contents

*Testing TOC...*
* [Installation on RPi](#installation-on-rpi)
* 

1. The github repo is cloned to local. 
1. The repo package is installed `pip install setup.py`
    1. The [setup.py](https://github.com/MarcusJones/donkey_ai/wiki/Install:-options-in-setup.py) script has various options set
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





