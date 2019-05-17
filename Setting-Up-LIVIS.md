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
Specify image directory
```source_path="sampleImgs"
img_dir="$svcl_dir/images/20190514_001/"
dest_path="$ssh_key:$img_dir"
```
After this specification, simply run `bash deploy.sh`
