## The Feature
This feature installs an OpenWeatherMap API key at
`$HOME/.apikeys/openweathermap.key` which is used by a custom polybar weather
module to display the current temperature and weather.


## Configuration
In the `/conf/weather-polybar-module` folder, a `openweathermap.key` file can
be created containing an OpenWeatherMap key which can be obtained from
https://home.openweathermap.org/api\_keys.
This is used to retreive weather information for polybar.
An account is required to generate an API key.

Here's a sample openweathermap.key file:
```
wdawdklk2lkwjdwia2j2ij
```
Make sure the file contains nothing except the API key.

If this file does not exist or does not contain a key, you will be prompted for
one during the installation process.
