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
1. Log into SVCL Server

2. Open CoRD
```
open -a coRD
```

3. Mount data volume
```
#username odroid | pw: odroid
open smb://spcuser:odroid@192.168.1.110
```

4. Deploy imaging system
```
cd ~/Desktop/LIVIS/LIVIS_automate
./deploy.sh
```

5. Enter date directory `20190523/001`

4. View images
http://www.svcl.ucsd.edu/people/lekevin/plankton/hab_in_vitro/images/20190516/002/0000000000_static_html/spcdata.html


# Export data back to svcl server
```
python export_data.py /Users/spcuser/Documents/$date/00000_static_html/js/database.js
```


# Common Q&A
Manual save
```
scp -r plankton@gpu1:/data6/phytoplankton-db/hab_in_vitro/images/20190528/001/00000_static_html /Volumes/LACIE\ SHARE/20190528
```