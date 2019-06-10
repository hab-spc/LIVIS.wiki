# Setting up the LIVIS
First clone the repo then follow the next couple of steps until `Running the Script`.

## SSH Authentication

`ssh-keygen -t rsa`

- click enter for the next two questions, opting out of the passphrase

`ssh-copy-id demo@198.51.100.0`

## Repo initialization
```
git clone https://github.com/hab-spc/LIVIS.git hab_invitro
git submodule update --init --recursive
```
When updating repo with submodules use:
`git submodule update --recursive --remote`

**Set up done!**

# Running the script
Prior steps:
0. Open a local terminal on the mac

Three steps to get images and deploy the model.
1. Log into SVCL Server (Cisco Anyconnect)

2. Open CoRD
```
open -a coRD
```
Log into the HAB server.
This is only to open up the remote computer access. We will not be using the coRD terminal.

3. Mount data volume (All steps, including this step, should be executed on the local terminal)
Go back to your local terminal and run the command below. After running the command below and logging in, select `data` as the volume to mount. If it doesn't show, it might already be mounted. To verify, go onto the finder and check under `Shared/192.168.1.110` to see if the `data` is there.
```
#username odroid | pw: odroid
open smb://spcuser:odroid@192.168.1.110
```

Expected screen login:


4. Deploy imaging system
```
cd ~/Desktop/LIVIS/LIVIS_automate
./deploy.sh
```
Expected output: Computer should ask for the date directory in this format: 
"Enter date and sample run for data storage location, followed by [ENTER]:"

5. Enter date directory `20190523/001`

6. Secure copy the data back to the local directory

# Export data back to svcl server
```
python export_data.py /Users/spcuser/Documents/$date/00000_static_html/js/database.js
```


# Common Q&A
**How to fix computer problems 101, when working with an engineer:**
1. Send a screenshot of the error
2. Explain what the error is
3. Explain how you got the error
4. Explain what was the result you were expecting
5. Be patient :) The data isn't going anywhere

# ======== Begin Common Q&A ======== # 
Q: Imaging isn't taking place?/Getting stuck on `Camera starts in 5 seconds...`?
> - A: Hit `Ctrl-C`. It should exit the script. Next just run `./deploy.sh` again. The error could be due to the camera acting slow, so we just need to reset it.

Q: CUDA_Memory error?
> - A: This means that the GPU is full. At this point, notify the engineering team that you received a GPU error and need to run the prediction again. Give them the date directory you've entered.

Engineering team: To resolve this, deploy the classifier again from another GPU card.
```
cd "$root/LIVIS_automate/hab-ml/"
deploy_data="$root/images/< DATE >/00000"
CUDA_VISIBLE_DEVICES=< GPU CARD > python main.py --mode deploy --batch_size 16 --deploy_data $deploy_data --model_dir $model_dir --lab_config
```
Q: The terminal said it finished predicting, but no predictions on image screen?
> - A: It might be rare for this to happen, but this would usually be due to an update to the `addPredictions.py` script and not making the changes full circle. To resolve this, hit up an engineer. At this point, the images won't be saved to the local machine, so you should retrieve with the following command:
```
scp -r plankton@gpu1:/data6/phytoplankton-db/hab_in_vitro/images/<DATE + SMPL> /Volumes/LACIE\ SHARE/< DATE >
```
Q: Need to rerun spcconvert?
> - A: Below are handy commands for it:
```
date=<DATE/SMPL> #20190530/001
root_dir=/data6/phytoplankton-db/hab_in_vitro
cd "$root_dir/LIVIS_automate/SPCConvert"
python spcconvert.py "../../images/$date/00000"
```
# ========== End Common Q&A ========== # 
