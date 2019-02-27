## Example configuration
```json
{
  "host-ip": "192.168.1.77",
  "remotes": [
    {
       "name": "PC",
       "type": "win10",
       "ip": "192.168.1.99"
    }
  ],
    
  "startModule": "volume-mixer",

  "audioDevices": ["DAC", "Sound Bar"],  
  "modules": ["volume-mixer", "pc-stats", "light-control", "weather"],
  
  "currentModules": [
    {
      "name": "Volume Mixer",
      "id": "volume-mixer",
      "icon": "levels-adjustment.png",
      "script": "volume-mixer.js",
      "css": "volume-mixer.css",
      "settings": "volume-mixer.json",
      "requires-server": true
    },
    {
      "name": "Peformance Stats",
      "id": "pc-stats",
      "icon": "dial.png",
      "script": "pc-stats.js",
      "css": "pc-stats.css",
      "settings": "pc-stats.json",
      "requires-server": true
    },
    {
      "name": "Smart Bulb Control",
      "id": "light-control",
      "icon": "bulb.png",
      "script": "light-control.js",
      "css": "light-control.css",
      "settings": "light-control.json",
      "requires-server": false
    },.
    {
      "name": "Weather",
      "id": "weather",
      "script": "weather-control.js",
      "css": "weather.css",
      "settings": "weather.json",
      "requires-server": false
    }
  ],
  
  "quickIcons": [
    {
      "id": "power-button",
      "icon": "power-button.png",
      "script": ""
    },
    {
      "id": "audio-device",
      "icon": "volume.png",
      "script": ""
    },
    {
      "id": "screenshot", 
      "icon": "photo-camera-filled.png",
      "script": ""
    }
  ]
}

```

## Settings for View-settings.json
`host-ip`: [required] The IP of the Client, used for redirecting from Spotify.
`remotes`: [optional] An array of the different remotes the client can connect to for the server,
`use-toastify`: [optional] Boolean of whether you want to use [Toastify](https://github.com/aleab/toastify) for controlling Spotify playback. 
`modules` :[required] An array of strings of the modules' ids you would like to use.
`startModule`: [required] The module's ID you would like to have as the start module.
`audioDevices`: [optional] An array of the audio devices that can be switched between.
