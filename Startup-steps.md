# 1. Find car
Laptop 192.168.2.137
Pi 192.168.2.127

1) usr@host ~ $ sudo donkey findcar # Scan for car
2) usr@host ~ $ ping x.x.x.x # If you know the IP or resolved hostname
3) usr@host ~ $ 

If not found, log into the Pi:

1) pi@dtwo ~ $ ping google.com # Check for network
2) pi@dtwo ~ $ 

# 2. Connect

Normal start
1) Connect to car from host

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Search for the IP
~/git/donkey/donkey findcar # Retruns IP

# Test the IP
ping xxx.xxx.xxx.xxx # Use IP
# Host name is 'dtwo'
ping dtwo # DOES NOT WORK
ping dtwo.local # This works

# SSH into the RPi
ssh pi@dtwo
asdfasdf # Password
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

# 3. Start driving
2) At the RPi SSH CLI

1. Go  into d2 directory (where this car template project was created) 
2. Run python  manage.py drive 
3. This starts a  web server at <pi ip address>:8887 4.   

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# 
cd d2
python manage.py drive
# OR
ddrive # alias = python manage.py drive
jsdrive #alias = python manage.py drive --js

# Check the http server
# <pi ip>:8887/drive
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Start recording: CIRCLE

# 4. Transfer JPG to host laptop

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
# Transfer from pi to Laptop
rsync -r pi@dtwo:~/d2/data/tub_30_18-03-28 ~/d2/data
rsync -r pi@dtwo:~/d2/data/tub_47_18-04-08 ~/d2/data
rsync -r pi@192.168.2.137:~/d2/data/tub_51_18-04-09 ~/d2/data
rsync -r pi@192.168.2.160:~/d2/data/tub_61_18-04-11 ~/d2/data


# Transfer, verbose: 
rsync -rv pi@dtwo:~/d2/data/tub_30_18-03-28 ~/d2/data

# Sync a directory
rsync -r pi@dtwo:~/d2/data/  ~/d2/data/

rsync -opts <sourcedir> <targetdir>
     -v, --verbose               increase verbosity
    -r, --recursive             recurse into directories

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

## 5. Train model
## 6. Transfer model to car
## 7. Autonomous drive

