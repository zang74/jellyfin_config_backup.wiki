## One-liner install

This is a one-step command-line install run from SSH, which means it must be run from an account with administrator privileges. It is meant to be run in userspace, but requires certain read and write permissions. That means the account using the script needs permissions to both read the jellyfin config, as well as write privileges to the destination and (optional) logfile locations.

A visual guide to make sure you have SSH access.

SSH into your Synology with a user account with appropriate SSH privileges, and cut & paste the following: 
```
mkdir -p ~/scripts/ && wget -O ~/scripts/jellyfin_config_backup.py https://raw.githubusercontent.com/zang74/jellyfin_backup/master/jellyfin_config_backup.py && chmod +x ~/scripts/jellyfin_config_backup.py
```

[If you don't know how to log into SSH on your Synology](https://github.com/zang74/jellyfin_config_backup/wiki/Making-sure-you-have-SSH-access)

## GIT Installation
This requires the GIT package be installed on your DSM from the Synology Package Center. This method assumes you know more than just the basics on Linux privileges and command-line arguments, and can move files via command-line to where you want them to live. I've added it simply because many might not be cool with the idea of running a one-liner command from the internet. If you install in this method, make sure you remember where you put it; it'll be important for later.
```
git clone git@github.com:zang74/jellyfin_config_backup.git
cd jellyfin_config_backup
chmod +x jellyfin_config_backup.py
./jellyfin_config_backup.py -h
```

## Installation Using File Station

In all these instructions, I've simply used a place holder username of 'user'. Don't assume this is something you need to look for. You'll want to look for your own user name.

You'll also need to download the script to your computer.

***

Find the main menu.

<img width="400" alt="FSinstall Step 1" src="https://user-images.githubusercontent.com/5435684/177073014-a53f2e04-b9cb-462e-a57f-63211fcc63bf.png">

***

Under the menu you'll see "File Station", click it.

<img width="400" alt="FSinstall Step 2" src="https://user-images.githubusercontent.com/5435684/177073017-123f6167-7c7b-4241-95f6-2a3a47e58df0.png">

***

Look for "**Homes**" under the left hand side bar. Click on it and make sure you see your user directory on the right hand side. Double click it.

<img width="500" alt="FSinstall Step 2b" src="https://user-images.githubusercontent.com/5435684/177073020-bd222386-b6e4-43d3-82a3-738381a2edb0.png">

***

Within your user directory, click the "**Create**" button at the top of the window. Select "**Create folder**"

<img width="400" alt="FSinstall Step 3" src="https://user-images.githubusercontent.com/5435684/177073968-c6d22dce-122a-4b2f-8f03-2023c2725f6c.png">

***

You'll be asked to give the folder a name. Name it "scripts" (all lower case).

<img width="400" alt="FSinstall Step 4" src="https://user-images.githubusercontent.com/5435684/177073022-46989cb5-e2ac-4271-a971-0c20f59954c7.png">

***

The directory "**scripts**" will now show up in your home directory. Double click it to open it.
<img width="500" alt="FSinstall Step 5" src="https://user-images.githubusercontent.com/5435684/177073023-a36ad1f5-64b5-4b47-aced-1ebb0e3312cb.png">

***

Within the "**scripts**" directory, click "**Upload**" and select "**Upload - Overwrite**". You will then need to find the jellyfin_config_backup.py script. It's probably wherever your browser's downloads are kept. Select it and click "okay" or "open" or whatever term your platform uses for confirmation.

<img width="400" alt="FSinstall Step 6" src="https://user-images.githubusercontent.com/5435684/177073024-1744c57b-5627-47e2-a19a-5b24e9712a05.png">

***

You should now be able to visually confirm that the script has been uploaded.

<img width="500" alt="FSinstall Step 7" src="https://user-images.githubusercontent.com/5435684/177073026-6cc1eb90-0841-49d9-9c10-399f6b7ec171.png">

***

[NEXT: How to set it up to run from within Task Scheduler](https://github.com/zang74/jellyfin_config_backup/wiki/Setting-up-Synology-Task-Scheduler)