# PHILIPS TV (2015+) UNOFFICIAL API REFERENCE

**Update 2021-01-17:** All the docs have been moved to the repo now. I will leave these wiki pages here not to break any links, but for the most recent version of the documentation please check the [docs in the repo](https://github.com/eslavnov/pylips/blob/master/docs/Home.md).

**Update 2020-30-12:** Two years into this project and I have finally thought of looking deeper into my Android TV. I was able to extract and decode the API and now I have its full source code in a fully readable format. I did not spend too much time researching it since I feel like all the endpoints have already been discovered, but it's certainly an interesting read for anybody curious about how this API works/who developed it for Philips. You can see all the endpoints, parameters they take and the exact logic for any part of the API - anything you want. You'll need to grab `/system/priv-app/xtv/oat/arm/xtv.odex`, then use [vdexExtractor](https://github.com/anestisb/vdexExtractor) and [jadx](https://github.com/skylot/jadx) to see the Java code.


***

The TV's API is roughly based on [JointSpace](http://jointspace.sourceforge.net/) with a current version of 6.2. The only available official documentation that I was able to find is for JointSpace version 1, which is incredibly outdated. 

Since no official API documentation is available, I've decided to collect and document to the best of my knowledge all endpoints that are working in API version 6+ (Philips TVs 2016-2018). Most of these endpoints should work for API version 5 as well (2015 Philips TVs), but your mileage may vary. This API reference is based on:
* [Official JointSpace documentation](http://jointspace.sourceforge.net/projectdata/documentation/jasonApi/1/doc/API.html)
* Community endpoints (various endpoints discovered by the community over the years)
* Endpoints discovered by using a man-in-the-middle attack on an iPhone running an official Philips TV remote app (this finally allowed to discover an endpoint responsible for toggling 'Ambilight + Hue' mode among other things)

All endpoints in API reference are tested and fully working unless explicitly marked otherwise. Any comments, new endpoints and fixes to the API reference are incredibly welcome.

**Differences between Android TVs and non-Android TVs**
1) Android TVs require pairing, non-Android do not need it
2) Android TVs need to send username/password with the requests, non-Android do not need it
3) Android TVs use `https://`, non-Android TV use `http://`
4) Android TVs primarily use port 1926, non-Android TV use port 1925 only

**General endpoint format**

`%protocol% + %ip_address% + ":" + %port% + "/" + %api_version% + "/" + %endpoint%`

**Sending requests**

Send requests with the tool's `get` or `post` commands or use cURL:

```curl -X GET --digest --insecure -u %username%:%password% https://%ip_address%:1926/6/%endpoint%```

```curl -X POST --digest --insecure -u %username%:%password% https://%ip_address%:1926/6/%endpoint% -d '%body%'```

## TABLE OF CONTENTS
&nbsp; &nbsp; &nbsp; &nbsp; **Ambilight:**
1. [Ambilight power (GET)](https://github.com/eslavnov/Pylips/wiki/Ambilight-power-(GET))
1. [Ambilight power (POST)](https://github.com/eslavnov/Pylips/wiki/Ambilight-power-(POST))
1. [Ambilight supported styles (GET)](https://github.com/eslavnov/Pylips/wiki/Ambilight-supported-styles-(GET))
1. [Ambilight config (GET)](https://github.com/eslavnov/Pylips/wiki/Ambilight-config-(GET))
1. [Ambilight config (POST)](https://github.com/eslavnov/Pylips/wiki/Ambilight-config-(POST))
1. [Ambilight cached (GET)](https://github.com/eslavnov/Pylips/wiki/Ambilight-cached-(GET))
1. [Ambilight cached (POST)](https://github.com/eslavnov/Pylips/wiki/Ambilight-cached-(POST))
1. [Ambilight mode (GET)](https://github.com/eslavnov/Pylips/wiki/Ambilight-mode-(GET))
1. [Ambilight mode (POST)](https://github.com/eslavnov/Pylips/wiki/Ambilight-mode-(POST))
1. [Ambilight lounge (GET)](https://github.com/eslavnov/Pylips/wiki/Ambilight-lounge-(GET))
1. [Ambilight lounge (POST)](https://github.com/eslavnov/Pylips/wiki/Ambilight-lounge-(POST))
1. [Ambilight proccesed (GET)](https://github.com/eslavnov/Pylips/wiki/Ambilight-proccesed-(GET))
1. [Ambilight measured (GET)](https://github.com/eslavnov/Pylips/wiki/Ambilight-measured-(GET))
1. [Ambilight topology (GET)](https://github.com/eslavnov/Pylips/wiki/Ambilight-topology-(GET))

   **Applications:**
1. [Applications (GET)](https://github.com/eslavnov/Pylips/wiki/Applications-(GET))
1. [Activities current (GET)](https://github.com/eslavnov/Pylips/wiki/Activities-current-(GET))
1. [Activities launch (POST)](https://github.com/eslavnov/Pylips/wiki/Activities-launch-(POST))

   **Audio:**
1. [Audio (GET)](https://github.com/eslavnov/Pylips/wiki/Audio-(GET))
1. [Audio (POST)](https://github.com/eslavnov/Pylips/wiki/Audio-(POST))

   **TV channels:** 
1. [Channel list (GET)](https://github.com/eslavnov/Pylips/wiki/Channel-list-(GET))
1. [EPG source (GET)](https://github.com/eslavnov/Pylips/wiki/EPG-source-(GET))
1. [Recordings (GET)](https://github.com/eslavnov/Pylips/wiki/Recordings-(GET))

   **TV settings:**
1. [Settings menu (current) (POST)](https://github.com/eslavnov/Pylips/wiki/Settings-menu-(current)-(POST))
1. [Settings menu structure (GET)](https://github.com/eslavnov/Pylips/wiki/Settings-menu-structure-(GET))
1. [Settings menu update (POST)](https://github.com/eslavnov/Pylips/wiki/Settings-menu-update-(POST))

   **TV remote control:**
1. [Input key (POST)](https://github.com/eslavnov/Pylips/wiki/Input-key-(POST))
1. [Power state (GET)](https://github.com/eslavnov/Pylips/wiki/Power-state-(GET))

   **Other:**
1. [System (GET)](https://github.com/eslavnov/Pylips/wiki/System-(GET))
1. [Storage (GET)](https://github.com/eslavnov/Pylips/wiki/Storage-(GET))
1. [Timestamp (GET)](https://github.com/eslavnov/Pylips/wiki/Timestamp-(GET))
1. [Notifychange (POST)](https://github.com/eslavnov/pylips/wiki/Notify-change-(POST))