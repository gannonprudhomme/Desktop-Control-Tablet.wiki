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
   ]
}

``

## Settings for View-settings.json
`host-ip`: [required] The IP of the Client, used for redirecting from Spotify.
`remotes`: [optional] An array of the different remotes the client can connect to for the server,
`use-toastify`: [optional] Boolean of whether you want to use [Toastify](https://github.com/aleab/toastify) for controlling Spotify playback. 
