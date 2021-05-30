
## Installation
* [Read manuals](https://github.com/LonamiWebs/Telethon)  

1. Clone:
    * `git clone https://github.com/sertraline/awful-bot && cd awful-bot`  
2. Set up:
    1. Set up virtual environment: `python3 -m venv env`
    2. Enter venv:
        * `source env/bin/activate` on Linux
        * `env\Scripts\Activate.ps1` on Windows (Powershell, use Activate.bat for CMD)
    3. Install requirements: `pip install -r requirements.txt`  
3. Edit `config.py` according to configuration entry: [[Bot configuration]]
4. Log in, enter your phone number and login code: `python3 bot.py`

## Usage   
Run: `python3 bot.py`  
Run in the background: `exec nohup python3 -u bot.py &`  
For Windows: `python bot.py`  

`logs` folder will be created that will contain chat logs sorted by year, month and day.

## Contents
1. [Logging](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#logging)
2. [Private commands](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#private-commands)
     * [Saving media](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#saving-media)
     * [Interaction](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#interaction)
     * [List management](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#list-management)
     * [Messages removal](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#messages-removal)
     * [Accessing log file](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#accessing-log-file)
3. [Public commands usage](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#public-commands-usage)
    * [Curl](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#curl)
    * [GeoIP](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#geoip)
    * [IP lookup](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#ip-lookup)
    * [Calculator](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#eval)
    * [Weather](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#weather)
    * [Optical image recognition](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#optical-image-recognition)
    * [Translator](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#google-translate)
    * [Youtube downloads](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#youtube-dl)
    * [Youtube search](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#youtube-search)
    * [VK downloads](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#vk-dl)
    * [Ping](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#ping)
    * [Shazam](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#shazam)
    * [Image tools](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#image-tools)
    * [Video tools](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#video-tools)

### [Logging](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
Bot will log user `is_joined` and `is_left` events, message edits, filetype+filesize, stickers (only the name).

Edits will be shown with diff, only if the original message was logged already:

![example](https://github.com/sertraline/awful-bot/raw/main/exm.png)
  
```
[2020-04-15 21:39:48]   |            [2344]              |         [ sol lucet omnibus ]
^^^ date of the event   | ^^^ message ID in the chat     | ^^^ name of the chat message was sent to
>>> user (user 1 id) TO user (user 2 id) [user 2 message id in the chat]
QUO [quote of user 2 message]
MSG user 1 message
```
Chat message ID is marked with red color. In edited messages it is located behind ">>>" because it points at already existing message. In each chat message IDs start from 0 and are incremented with each user message.  

Old log files (timedelta day=-2) will be packed in .zip file with corresponding filename.

### [Private commands](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
Private commands work only if they are sent by yourself to yourself, i.e to 'Saved Messages' dialog.  

Send `!private` to yourself to get a list of all available private commands.  

#### [Saving media](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
You can track a specific user for media. You can do it manually or through simple interaction interface.  

For manual track you have to know user ID, which can be found in 4 ways:  
1. With `!ids` command to display list of all user IDs fetched by bot, from newer to older;  
2. With `!dialogs` command to display list of all your dialogs in the client;  
3. With `!info username` command to find a specific user by his username or nickname.  
4. Looking for ID in the log file.  

Knowing the ID, you can use the following:  
`!track_voice 123456789`  
`!track_images 123456789`  
`!track_messages 123456789`  

After that, all images and voices from 123456789 will be fetched in separate folders, and, if SFTP is enabled, uploaded to a remote SFTP server. All `track` commands will forward tracked message to 'Saved Messages' dialog.  

#### [Interaction](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
Using `!ids` and `!dialogs` commands you will call a simple interaction interface which you can navigate through using commands `next` to get next page of items (if available) or `get row` to select rows in displayed table.  

The table looks like that:  
```
[1] Item 1
[2] Item 2
...
```  

To select any of two items you would type `get 1` or `get 2` in the chat it was called (if method is not private: currently all methods are private).  

Using `!ids` and `!dialogs` in the chat, the result of your selection will give you ability to get selected user info, add to blacklist, whitelist or set him on track for media.  

#### [List management](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
Manage your whitelist, blacklist and track lists by using `!manage` command. Using it without arguments will display available lists for management:  
```
whitelist
blacklist
image_tracker
voice_tracker
msg_tracker
```  

Then you can use `!manage msg_tracker` to get a list of chats and users which messages are being tracked.  

#### [Messages removal](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
To remove N messages from the chat you want, you can use `!remove`.  

To remove 10000 messages from `testchat`:  
`!remove 10000 testchat`  

Instead of username (`@testchat`) IDs can be used as well.  

#### [Accessing log file](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
If bot is hosted on a remote server you can access its log file.

Send `!log` to get your current log file.
Send `!last` to get last 8 events from the log file or `!last N` to get last N events: `!last 15`

## [Public commands usage](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
You can change the ending (@moe) and the beginning (!) of command in `config.py`. 

Full list of supported commands with default configuration:  

#### [Curl](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
`!curl@moe http://website.com/`  
Makes a request to specified domain and returns response headers: similar to curl -I  

#### [Geoip](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
`!geoip@moe 1.1.1.1`  
Returns location for specified IP address.  

#### [IP lookup](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
`!getip@moe http://website.com/`  
Returns IP of specified domain name.  

#### [Eval](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
`!eval 2+2`  
Evaluates expression: has restrictions on input to protect itself from unsafe execution. 

#### [Weather](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
`!weather@moe Moscow`  
Returns weather for specified city.  

#### [Optical image recognition](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
```
Reply or send media with !ocr_eng command
Language list:
  [eng, rus, fra, jav, ell, hin, ita, chi, san, pol, ukr, deu, ara, spa]
Reply to any image with command to OCR it.
```  
Optical recognition of image. Language lists are managed in configuration entry. You can add your packs manually.  

#### [Google translate](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
```
Languages list:
  [ru, ja, en, uk, pl, de, fr, no, es, fi, hy, pt, ar, zh, cs, el, he, it, hr]
Usage:
  !tren text
  !trpl Poland can into space
Reply to any message with command to translate it.
```  
Translates text or message you replied to with specified language in command.  

#### [Youtube-DL](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
```
Youtube-dl:
  !youdl@moe http://link.to/thevideo
  !youdl@moe 360 http://link.to/thevideo
  Will download video in 360p
Available quality: 360/480/720
```  

#### [Youtube search](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
```
Youtube search:
  !youtube <song name>
```  

#### [VK DL](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
```
Download audios from VK post:
  !vkdl link_to_wall_post
  In zip format: !vkdl link_to_wall_post zip
``` 

#### [Ping](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
`!ping`  
Responds to this command with replies defined in `config.py`.  

#### [Shazam](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)
`!shazam <song>` or reply with `!shazam` to song.  

#### [Image tools](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
`!image grayscale`  
Returns grayscale image for image you applied this command to.  


`!image rotate [degree]: !image rotate 90`  
Rotates image to specified degree.  


```
!image resize [fx] [fy] [interpolation]:
      !image resize 2.5 2.5 linear
      !image resize 2 2
      interpolation: cubic, linear, lanczos, nearest
```  
Returns resized image, has limits to avoid OOM.  

`!image denoise [filter_strength]: !image denoise 13`  
Attempts to remove noise from image, may result in blurry images.  


`!image flip [v|h]: !image flip h`  
Flips image vertically or horizontally.
  
#### [Video tools](https://github.com/sertraline/awful-bot/wiki/Installation-and-usage#contents)  
**Requires ffmpeg to be installed on host server.**  

**When applied to video**: `!video resize fx fy [/*]`  
Returns resized gif (gifs are stored as mp4).  
`/` specifies downscale filter.  
`*` specifies upscale filter.  
Applies downscale when no filter is specified.  

To make gif 2x smaller: `!image resize 2 2 /`  
To make gif 2x larger: `!image resize 2 2 *`  

**When applied to picture**: `!video animate [-+]`  
Returns animated image (360 degree rotation).  
`+` specifies inverse animation direction, `-` is the default.  
