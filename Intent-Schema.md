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
      "type": "web",
      "data": "http://example.com"
    }
  ],

  // request metadata to be provided on the following request
  // Not implemented yet
  "metadataRequest": ["geo", ...],

}
```