## Open up DSM's web UI and find Control Panel
Control Panel is by default on the left-hand side of the desktop. If you don't know how to access Synology DSM via a web browser, [here are instructions](https://kb.synology.com/en-au/DSM/tutorial/Unable_to_Locate_NAS).

<img width="178" alt="jfcb step1" src="https://user-images.githubusercontent.com/5435684/176910185-c1b25ad7-0721-42fd-8a71-e2a93b331dc8.png">

## Click on "Task Scheduler"
<img width="500" alt="jfcb step2" src="https://user-images.githubusercontent.com/5435684/176910215-5156215a-e1af-4b86-8221-6e6c188f313d.png">


## Create a new task
Click on "Create"

<img width="500" alt="jfcb step3" src="https://user-images.githubusercontent.com/5435684/176910232-72602f22-e058-4f86-8855-7fd75975a29d.png">


***

Click on "**User-defined script**" under "**Scheduled Task**"

<img width="500" alt="jfcb step4" src="https://user-images.githubusercontent.com/5435684/176910249-d6cb9bd7-74ce-40eb-9c5c-d5eb4369a43d.png">


***

Under the **General** tab, give the **Task** a reasonable, identifiable name like "Backup Jellyfin Config", and make sure it runs as your **User** (replace "user" with your selected DSM username). And of course, make sure it's **Enabled**.

<img width="500" alt="jfcb step5" src="https://user-images.githubusercontent.com/5435684/177068234-dffd5fec-952e-41a4-ace7-42f1d9b8f978.png">


***

Under the **Schedule** tab, set "**Run on the following days**" to what works best for you…

<img width="500" alt="jfcb step6" src="https://user-images.githubusercontent.com/5435684/176910300-8d95db78-5a84-4aac-9204-8cad9e159abe.png">


***

…And the **Time**. While it's strongly recommended not to repeatedly back up the metadata directory, if you do so it's in your best interests to set the scheduled time to when your Jellyfin server isn't likely to be used. Backing up metadata is both processor and time intensive, and may cause playback issues while it's being performed. Any time between 1:00am and 5:00am will make an excellent choice for those who prefer to sleep at night. 

NOTE: "**Every day**" under "**Frequency**" is a little confusing. It really should read "Every Selected Day", as it will only run on the days selected under "**Run on the following days**". 

<img width="500" alt="jfcb step7" src="https://user-images.githubusercontent.com/5435684/176920393-fd8fd233-ea4f-4c75-a969-4711c87881f5.png">


***

Finally, on the **Task Settings** tab, insert the script and its arguments under "**User-defined script**".

<img width="500" alt="jfcb step8" src="https://user-images.githubusercontent.com/5435684/176920373-6d7dce6e-e257-4328-b767-ce02907d0893.png">

At the very least, you need to input the script location followed by the config location and backup destination, like this:
`/path/to/jellyfin_config_backup.py -p '/path/to/jellyfin/config' -d '/path/to/backup/destination'`

If you've installed via the one-line WGET command and already use the recommended config location (`'/volume1/docker/jellyfin/config'`), all you need to include is the destination path and the script needs only be invoked as the following:
`/volume1/.scripts/jellyfin_config_backup.py -d '/path/to/backup/destination'`

Set the destination path (the `'-d /path/to/backup/destination'` part) to a network share path, an external drive path, or somewhere easily accessible. Any further Jellyfin Config Backup options (`-i`, `-m`, `-k [num]`, etc.) can be added on the same line.

## Optional

On this tab, if you have mail properly set up within DSM, you can send a confirmation or failure email after the script is run.

If you wish to run another action or script immediately after Jellyfin Config Backup has completed, simply add ` && /path/to/following/action` after all your JFCB script arguments.

<img width="500" alt="jfcb step9" src="https://user-images.githubusercontent.com/5435684/176922183-8e222645-0b53-411d-9e61-8274c1e1fe48.png">

## Test

Simply return back to the **Task Scheduler** Control Panel, make sure your new task is highlighted and click "**Run**" from the top buttons.

<img width="500" alt="jfcb step10" src="https://user-images.githubusercontent.com/5435684/177068268-1a74e646-79c9-4047-8925-6a9865c85aeb.png">

### NOTE:

It's highly recommended that you test the script after installation and setup using the optional `-l /path/to/logfile` to drop the initial log somewhere easy for you to find like a network share. This way, if there's any issue, you'll be able to check the logs without having to SSH in and go hunting through /var/log.