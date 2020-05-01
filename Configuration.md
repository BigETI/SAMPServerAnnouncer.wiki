# Description
This documentation will help you to set up SA:MP server announcer for your server.

# Configuration format
The configuration file for SA:MP server announcer must be a JSON file, and should be located at the root directory of a San Andreas Multiplayer server directory.

The configuration file name should be called
```
announce.json
```

# Example configuration
```JSON
{
  "announcers": [
    {
      "api": "legacy",
      "version": "0.3.7"
    },
    {
      "api": "legacy",
      "version": "0.3.DL"
    },
    {
      "api": "samp-servers-api",
      "useHTTPS": true
    },
    {
      "api": "sacnr-monitor-api",
      "useHTTPS": true
    }
  ],
  "errorLogPath": "announce-error.log",
  "ipv4ServiceURIs": [
    "https://ipv4.icanhazip.com/"
  ],
  "logPath": "announce.log"
}
```
# Example configuration (long version)
```JSON
{
  "announcers": [
    {
      "api": "legacy",
      "host": "server.sa-mp.com",
      "method": "GET",
      "port": 7777,
      "referer": "http://Bonus",
      "useCustomServerInfo": false,
      "useHTTPS": false,
      "userAgent": "SAMP/0.30",
      "version": "0.3.7"
    },
    {
      "api": "samp-servers-api",
      "host": "api.samp-servers.net",
      "method": "POST",
      "port": 7777,
      "referer": "",
      "useCustomServerInfo": true,
      "useHTTPS": true,
      "userAgent": "SAMPServerAnnouncer/1.1",
      "version": ""
    },
    {
      "api": "sacnr-monitor-api",
      "host": "monitor.sacnr.com",
      "method": "POST",
      "port": 7777,
      "referer": "",
      "useCustomServerInfo": false,
      "useHTTPS": true,
      "userAgent": "SAMPServerAnnouncer/1.1",
      "version": ""
    }
  ],
  "customServerInfo": {
    "core": {
      "ip": "127.0.0.1:7777",
      "hn": "SA-MP SERVER CLAN tdm [NGRP] [GF EDIT] [Y_INI] [RUS] [BASIC] [GODFATHER] [REFUNDING] [STRCMP]",
      "pc": 32,
      "pm": 128,
      "gm": "Grand Larceny",
      "la": "English",
      "pa": false,
      "vn": "0.3.7-R2"
    },
    "ru": {
      "lagcomp": "On",
      "mapname": "San Andreas",
      "version": "0.3.7-R2",
      "weather": "10",
      "weburl": "www.sa-mp.com",
      "worldtime": "10:00"
    },
    "description": "An awesome server! Come and play with us.",
    "banner": "https://i.imgur.com/Juaezhv.jpg",
    "active": true
  },
  "errorLogPath": "announce-error.log",
  "ipv4ServiceURIs": [
    "https://ipv4.icanhazip.com/"
  ],
  "logPath": "announce.log",
  "userAgent": "SAMPServerAnnouncer/1.0"
}
```

# `announcers` : *array*
Announcers are endpoints, where your server will be listed from. An announcer contains the following fields:
```JSON
{
  "api": "legacy",
  "host": "server.sa-mp.com",
  "method": "GET",
  "port": 7777,
  "referer": "http://Bonus",
  "useCustomServerInfo": false,
  "useHTTPS": false,
  "userAgent": "SAMP/0.30",
  "version": "0.3.7"
}
```
which in short is
```JSON
{
  "api": "legacy",
  "version": "0.3.7"
}
```
or for samp-servers-api
```JSON
{
  "api": "samp-servers-api"
}
```
or for SACNR Monitor API
```JSON
{
  "api": "sacnr-monitor-api"
}
```
## `api` : *string*
Specifies what API to use.
- "legacy" : *string*
    - Legacy endpoint, used officially by SA:MP.
- "samp-servers-api"
    - samp-servers-api endpoint, supports showing custom data about your server.
- "sacnr-monitor-api"
    - SACNR Monitor API endpoint, used by SACNR Monitor itself.

## `host` : *string* (optional)
Specifies the host of the endpoint.

## `method` : *string* (optional)
Specifies the HTTP method used for the request.

## `port` : *integer (unsigned 16-bits)* (optional)
Specifies a custom server port to announce.

## `referer` : *string* (optional)
Specifies the referer in the HTTP header.
SA:MP uses `http://Bonus` for some reason.

## `useCustomServerInfo` : *boolean* (optional)
Specifies if custom data should be sent to that endpoint.

This only works with the samp-servers-api API.

## `useHTTPS` : *boolean* (optional)
Specifies if the connection to the endpoint should use HTTPS instead of HTTP.

## `userAgent` : *string* (optional)
Specifies the user agent in the HTTP header.

For more information check [server versions](Server%20versions) at https://github.com/BigETI/SAMPServerAnnouncer/wiki/Server%20versions

## `version` : *string* (optional)
Specifies the server version sent to the endpoint.

The legacy API requires this field to be set.

For more information check [server versions](Server%20versions) at https://github.com/BigETI/SAMPServerAnnouncer/wiki/Server%20versions

# `customServerInfo` : *object* (optional)
This field specifies what custom data to send to the endpoints.

This only works, if the enpoint API is `samp-servers-api`.

The schema used in this field is equivalent to the [schema](https://github.com/Southclaws/samp-servers-api#accepts) documented at https://github.com/Southclaws/samp-servers-api#accepts

# `errorLogPath` : *string* (optional)
This field specifies what path the error logs should be written to.

If this field is null, empty or only whitespace, no error log file is created.

# `ipv4Address` : *string* (optional)
This field specifies what IPv4 address should be used at the endpoints.

If this field is null, empty or whitespace, then the IP address of the current connection is determined by specified IPv4 services.

It is only used for samp-servers-api endpoints.

# `ipv4ServiceURIs` : *array* (optional)
This field specifies what services to request, to determine the current IPv4 address of the client.

It is only used for samp-servers-api endpoints.

# `logPath` : *string* (optional)
This field specifies where to write logs.

If null, empty or whitespace, no logs are written.

# `userAgent` : *string* (optional)
This field specifies what user agent to specify in the HTTP header to use for the IPv4 services.