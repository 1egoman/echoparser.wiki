```javascript
{
  "phrase": "hello, world!",

  // extra data attached to the request
  "metadata": {

   // users current location
    "geo": {
      "coords": {
        "lat": 0,
        "lng": 0
      }
    },

    // capabilities of the device that is doing the query
    capabilities: [
      "doesLocalAlarm", // stores alarms locally and triggers them itself
    ],

  }
}
```