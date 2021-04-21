# Startup
To use this bot you need to obtain following:
1. API ID
2. API Hash  

You can get them here: https://core.telegram.org/api/obtaining_api_id  

Put obtained credentials to `config.py`.  
Example:
```
API_ID = 1234567
API_HASH = 'qwertyuiop12384sa'
```

By default bot has weather module enabled. To use it you need to also obtain OpenWeatherMap API key.  
You can get it by setting up an account on https://home.openweathermap.org/users/sign_in, then you can get a free API key in the settings.

Put obtained API key to corresponding block in config file. Example:
```
OWM = 'ddd929sdi2111abcd777788'
```  

# Modules  
If you don't plan to use any particular module, insert its name in IGNORED list located in `config.py`. You can look up for modules in `awful-bot/core/modules/` directory.  

If I wanted to disable evaluation module and tesseract module, my list would look like that:  
```
IGNORED = [
  'evaluate',
  'tesseract',
]
```  

# Debug
Set `DEBUG` to `True` in `config.py` to print out debug log in your terminal. This log can be found in bot directory named `debug.log`.  

# SFTP
Set `SFTP_ENABLED` to `True` in `config.py` to send saved media to remote SFTP server. Configure subsequent SFTP variables in config to your own as well.  

# Youtube-dl
If you want to use youtube-dl module and you have your own server, you can insert path to your video folder on your server and URL which will be appended to it (can be IP address as well) in the config.py.  

If no path and no url have been specified, bot will upload videos directly to telegram (may be a slow process).  

# Tesseract (Ubuntu)
If you want to use tesseract, you should install it and its language packs first.  

Install tesseract:  
```
sudo apt install tesseract-ocr
sudo apt install libtesseract-dev
```  
Install language packs:  
```
sudo apt install tesseract-ocr-eng tesseract-ocr-rus tesseract-ocr-fra tesseract-ocr-jav tesseract-ocr-ell \
tesseract-ocr-hin tesseract-ocr-ita tesseract-ocr-chi-sim tesseract-ocr-san tesseract-ocr-pol tesseract-ocr-ukr \
tesseract-ocr-deu tesseract-ocr-ara
```

Remove 'tesseract' from IGNORED list in config.py.  

# Eval
This bot provides `evaluate.py` module which uses `eval()` to calculate received expressions. Eval is not safe, however the command is being processed by regex before execution (`sub [^\d\.\*\+\-\/\(\)]`). Eval itself is being isolated from __builtins__: `{'__builtins__': None}` and being launched in a separate process which is terminated if it takes >3 seconds to execute.  

End user has no access to commands different from digits and math operands, so in theory there should be no possibility of retrieving builtins back.  

If you don't want to use this module anyway, add `'evaluate'` to the IGNORED list in `config.py` so it won't be loaded at the next bot launch.  


# VK API
Provide your VK login (email or phone number) and password in `config.py` to download music from VK posts. Remove `vkdl` module from IGNORED list in `config.py`.  

Download each song from wall post individually: `!vkdl https://vk.com/wall-post`  
Download all songs from wall post and pack in .zip file: `!vkdl https://vk.com/wall-post zip`  

Download playlist: `!vkdl https://vk.com/link_to_playlist`  
Accepts zip argument.

Download songs from user audios: `!vkdl https://vk.com/audios_some_id counter`, where counter is the number of songs to download (default=10).  
Does not accept zip argument due to filesize limits.  

All credits belong to [vk_api](https://github.com/python273/vk_api) project and its contributors.  

