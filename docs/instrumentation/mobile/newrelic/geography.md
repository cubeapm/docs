---
id: geography
title: "Geography"
slug: /instrumentation/mobile/newrelic/geography
sidebar_position: 7
---

**Mobile → Geography** shows users and sessions by country on a map. Click a country to see its regions and cities.

![The Geography tab: a world map coloured by number of users, a table of countries, and the regions and cities of the selected country](/img/mobile/geography.png)

Locations come from the device's IP address, looked up in a database file that you provide:

1.  Get a city level database in `.mmdb` format:
    - [DB-IP City Lite](https://db-ip.com/db/download/ip-to-city-lite): free, no account needed.
    - [MaxMind GeoLite2 City](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data): free, needs a MaxMind account. The paid GeoIP2 City works too.
1.  Unzip it, copy it to every CubeAPM node, and set its path in the [CubeAPM configuration](/configure):

    ```properties
    collector.geoip-database-file=/etc/cubeapm/dbip-city-lite.mmdb
    ```

1.  Restart CubeAPM. Data received from then on has a location.

Behind a load balancer or proxy, the device's IP address must be in a header. CubeAPM uses the first of these that the request has:

1.  `True-Client-IP`
1.  `CF-Connecting-IP`
1.  `X-Real-IP`
1.  `X-Forwarded-For`, its last address that is not private

:::info
If you have both a CDN and a load balancer, set the CDN to send `True-Client-IP` (Cloudflare sends `CF-Connecting-IP` already). Otherwise, users are placed at the CDN's edge servers.
:::

### Things to know

- CubeAPM uses the IP address only for the lookup, and does not store it. It stores the country, region and city, in the fields `geo.country.iso_code`, `geo.region.name` and `geo.locality.name`, which can also be searched in **Logs**.
- The database is read from your disk. CubeAPM does not download it, and does not send IP addresses to anyone.
- Follow the license of the database. DB-IP City Lite needs attribution to DB-IP.com. MaxMind's license also needs attribution, and asks you to delete old versions of GeoLite2 within 30 days of a new one.
- To update the database, replace the file and restart CubeAPM. If the file is missing or not valid, CubeAPM does not start.
- Cities are approximate, more so for mobile networks and VPNs.
