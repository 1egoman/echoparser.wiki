```javascript
{
  // the direct response of the device
  "outputSpeach": {
    "type": "PlainText",
    "text": "bla"
  },

  // end the current session?
  "shouldEndSession": false,

  // play audio on the device
  "outputAudio": {
    "type": "AudioLink | AudioLinkPlaylist",

    // For AudioLinkPlaylist
    "playlist": [
      {
        "name": "Media Title",
        "artist": "Artist Name",
        "src": "http://example.com/media.mp3"
      },
      {
        "name": "Media Title",
        "artist": "Artist Name",
        "src": "http://example.com/media.mp3"
      },
      // ...
    ],

    // For AudioLink
    "name": "Media Title",
    "artist": "Artist Name",
    "src": "http://example.com/media.mp3"
  },
      
    

  // stuff to send to other, connected devices
  // think browser extension that's linked that could open the link
  "outputContent": [
    {
      "type": "WebLink",
      "data": "http://example.com"
    },
    {
      "type": "AudioAlarm",
      "data": {
        "triggerAt": "2015-11-29T19:18:06.467Z", // new Date().toISOString()
        "alarmSound": "beep | ring | etc..." // we need a standard list of these TODO
      }
    },
    {
      "type": "DisplayImage",
      "data": {
        "src": "http://example.com/image.png",
        "caption": "This caption is next to the image"
      }
    }
  ],

  // actions that should be done by the device receiving
  "outputActions": [

    // media
    "play",
    "pause",
    "stop",

    // others?
  ],

  // request metadata to be provided on the following request
  // Not implemented yet
  "metadataRequest": [
    "geo",
    "alarm_remaining", // returns a list of all alarms that have been set on the device as {triggerAt: "", alarmSound: ""}
    ...
  ],

}
```