# For up to date documentation, it is now on the [plugcubed](https://plugcubed.net/roomsettings) site


## Setup
plugCubed requires a JSON file that can be publicly accessible with the correct headers.

Add "@p3=" followed by a link to the file the community description. (Must be over HTTPS)
```
  @p3=https://example.com/rs.json
```
The file can contain any of the settings that can be seen below.

**Note:** Because of security, the file MUST respond with the ''Access-Control-Allow-Origin'' header.
This MUST have a value of "https://plug.dj" or simply "*".

**Nginx:**
```nginx
add_header   Access-Control-Allow-Origin 'https://plug.dj';

//or

add_header   Access-Control-Allow-Origin '*';
``` 
**Apache:**
``` aconf
 Header set Access-Control-Allow-Origin "https://plug.dj"
 
//or 

 Header set Access-Control-Allow-Origin "*"
```
## Hosting

We offer hosting of your Room Settings at https://rss.plugcubed.net/

## Settings
Here you can see all the settings that can be set.
If a setting isn't set, then it will just be default.

| Setting | Default | Description | Example |
| ------- | ------- | ----------- | ------- |
| author | ```undefined``` | Who made the RS file? | ```"TAT"``` |
| colors.background | ```undefined``` | Change the background color of the room | ```"FF0000"``` |
| colors.chat.* | ```[]``` | Change the chat color of a rank | ```{"admin": "FF0000", "ambassador": "FFFF00", "bouncer": "FFFFFF", "cohost": "00FF00", "residentdj": "00FFFF", "host": "0000FF", "manager": "000000"\\}``` |
| colors.footer | ```undefined``` | Change the chat color of the footer | ```"FF0000"``` |
| colors.header | ```undefined``` | Change the chat color of the header | ```"FF0000"``` |
| css.font | ```[]``` | List of fonts that needs to be loaded | ```[ { "name": "Font 1 Name", "url": "Url to font" }, { "name": "Font 2 Name", "url": { "ttf": "Url 1 to font", "woff": "Url 2 to font" } } ]``` |
| css.import | ```[]``` | List of CSS files that needs to be imported | ```[ "http:\/\/example.com\/example1.css", "http:\/\/example.com\/example2.css" ] ``` |
| css.rule | ```[]``` | List of CSS rules | ```[ "#room-name": {     "color": "blue",     "font-variant": "small-caps" }, "#now-playing-media": {     "font-variant": "small-caps" } ]``` |
| images.background | ```undefined``` | Change the background image of the room | ```"http:\/\/example.com\/background.png"``` |
| images.booth | ```undefined``` | Set a booth image (Max 300x100px) | ```"http:\/\/example.com\/booth.png"``` |
| images.icons.* | ```[]``` | Change the chat icon of a rank | ```{ "admin": "http:\/\/example.com\/admin.png", "ambassador": "http:\/\/example.com\/ambassador.png", "bouncer": "http:\/\/example.com\/bouncer.png", "cohost": "http:\/\/example.com\/cohost.png", "residentdj": "http:\/\/example.com\/residentdj.png", "host": "http:\/\/example.com\/host.png", "manager": "http:\/\/example.com\/manager.png" } ``` |
| images.playback | ```undefined``` | Change the background image to the video player | ```"http:\/\/example.com\/playback.png"``` |
| rules.allowAutojoin | ```"true"``` | Allow p3 users to use Autojoin | ```"true"``` |
| rules.allowAutorespond | ```"true"``` | Allow p3 users to use AFK Autorepond | ```"true"``` |
| rules.allowAutowoot | ```"true"``` | Allow p3 users to use Autowoot | ```"true"``` |
| rules.allowEmotes | ```"true"``` | Allow p3 users to use custom emotes (Twitch currently) | ```"true"``` |
| rules.allowShowingMehs | ```"true"``` | Allow p3 users to see who mehed a song | ```"true"``` |
## Base file
You can use this as a start file for your RS file.
```json
{
    "author": "",
    "colors": {
        "background": "",
        "chat": {
            "admin": "",
            "ambassador": "",
            "bouncer": "",
            "cohost": "",
            "residentdj": "",
            "host": "",
            "manager": ""
        },
        "footer": "",
        "header": ""
    },
    "css": {
        "font": [],
        "import": [],
        "rule": {}
    },
    "images": {
        "background": "",
        "booth": "",
        "icons": {
            "admin": "",
            "ambassador": "",
            "bouncer": "",
            "cohost": "",
            "residentdj": "",
            "host": "",
            "manager": ""
        },
        "playback": ""
    },
    "rules": {
        "allowAutojoin": "true",
        "allowAutorespond": "true",
        "allowAutowoot": "true",
        "allowEmotes": "true",
        "allowShowingMehs": "true"
    }
}
```