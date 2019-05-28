# SSH Authentication

`ssh-keygen -t rsa`

- click enter for the next two questions, opting out of the passphrase

`ssh-copy-id demo@198.51.100.0`


# Repo initialization
```
git clone https://github.com/hab-spc/LIVIS.git hab_invitro
git submodule update --init --recursive
```
When updating repo with submodules use:
`git submodule update --recursive --remote`

# Running the script
Three steps to get images and deploy the model.
1. Run camera
```
# MATE terminal
cd Desktop
./run_camera
```
Save unix created folder. Check for the latest timestamp by `ls -all /home/odroid/data`.
2. Download images to local dir
```
# LOCAL terminal
./autoDownload.sh
# enter date dir
20190516/002
# enter remote unix converted date dir
XXXXXXXXXXXX
tar xopf /Users/spcuser/Documents/20190516/002/0000000000.tar.gz
```
3. Deploy classifier
```
cd /Users/spcuser/Desktop/LIVIS/LIVIS_automate
./deploy.sh
# enter date directory
20190516/002/0000000000
```
4. View images
http://www.svcl.ucsd.edu/people/lekevin/plankton/hab_in_vitro/images/20190516/002/0000000000_static_html/spcdata.html


# Export data back to svcl server
```
python export_data.py /Users/spcuser/Documents/$date/00000_static_html/js/database.js
```