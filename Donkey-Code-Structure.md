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
