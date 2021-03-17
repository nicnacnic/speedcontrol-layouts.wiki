## Contents

## Overview
Thank your for using speedcontrol-layouts! This user guide covers all the new features added by these layouts, and shows you how to customize them to your liking! Please note that this is not a user guide for [NodeCG Speedcontrol](https://github.com/speedcontrol/nodecg-speedcontrol), a full guide can be found on their Github repo.

As a reminder, if you're stuck and need some help, feel free to reach out to me on Discord!

## Features
### Tiltify
This bundle includes full support for Tiltify, using Tiltify's v3 API. Therefore, it can show pretty much anything you want from your campaign on stream. The way it's setup in this layout bundle is to show the donation total in intermission, and show incentives/prizes in the omnibar.

To enable Tiltify support, go into the config (```<path_to_nodecg>/cfg/speedcontrol-layouts.json```) and change ```USE_TILTIFY``` to true. Then, copy and paste your campaign ID and your authentication token. You can change the the API refresh time by changing the value of ```TILTIFY_REFRESH_TIME```. The value is in milliseconds.

Your campaign ID can be found in your campaign URL. It is a 5-digit number. To get your authentication token, go to Dashboard > My Account > Connected Accounts > Your Applications. Click on ```Create Application```, enter a name (doesn't matter what), and enter a redirect URL. It does not matter what your redirect URL is as it is not used by the layouts. Finally, click on ```Save Changes``` and copy/paste the secret key to ```TILTIFY_AUTH_TOKEN```.

Make sure to save the file, then launch NodeCG. If everything is correct, your donation total should be showing in the intermission scene and the omnibar! To customize what is shown in the omnibar, please look below at [omnibar](https://github.com/nicnacnic/speedcontrol-layouts/wiki/User-Guide#omnibar).

```bash
"USE_TILTIFY": true,
"TILTIFY_CAMPAIGN_ID": 12345,
"TILTIFY_AUTH_TOKEN": "YourTiltifyAuthTokenHere",
"TILTIFY_REFRESH_TIME": 5000,
```
### Omnibar
The omnibar is a must-have feature for every marathon! You're able to customize what's shown 

### Customizable Host
