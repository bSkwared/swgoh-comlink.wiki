## Table of Contents
1. [Setup](/Getting-Started#setup)
   - [Environment Variables](/Getting-Started#environment-variables)
   - [Deploying with Docker](/Getting-Started#deploying-with-docker)
2. [Documentation](/Getting-Started#documentation)
   - [Built in Documentation](/Getting-Started#built-in-documentation)
   - [Additional Documentation](/Getting-Started#additional-documentation)
3. [Endpoints](/Getting-Started#endpoints)
   - [/enums](/Getting-Started#enums)
   - [/metadata](/Getting-Started#metadata)
   - [/localization](/Getting-Started#localization)
   - [/data](/Getting-Started#data)
   - [/player](/Getting-Started#player)
   - [/playerArena](/Getting-Started#playerarena)
4. [Testing](/Getting-Started#testing)

<br />

## Setup
SWGoH Comlink is provided in several ways:
- **Docker Image:** An executable docker image can be obtained via the gitlab container registry at `registry.gitlab.com/swgoh-tools/swgoh-comlink:latest`. This image can be imported into [Docker&#8599;](https://www.docker.com/) or any other container runtime environment that accepts Docker Images.
- **Binary executable:** A binary can be downloaded from [github&#8599;](https://github.com/sw-goh-tools/swgoh-comlink/releases). Binaries are provided on a best effort basis with each release.

It is recommended to run Comlink as a container.

### Environment Variables

- **`APP_NAME`** | Required \
The name of your tool/application that will be used to identify your tool in the requests sent to the games APIs. Can also be specified using the `--name` or `-n` flag at the command line, but the environment variable method is recommended.
- **`PORT`** | Optional \
Specifies which port to expose. Default is `3000`. Can also be specified using the `--port` or `-p` flag at the command line. The chosen number is more important to set when not using Docker. When running using docker it doesn't matter as much, you just need to set the external port.

### Deploying with Docker

The gitlab ci/cd process automatically publishes images to the gitlab container registry.

Updated images can be pulled and deployed directly from the registry.  Existing containers should be stopped and removed using a process similar to the below.

```sh
docker pull registry.gitlab.com/swgoh-tools/swgoh-comlink:latest
docker stop swgoh-comlink
docker rm swgoh-comlink
docker run --name swgoh-comlink \
  -d \
  --restart always \
  --network swgoh-comlink \
  --env APP_NAME=your-app-name-goes-here \
  -p 3200:3000 \
  registry.gitlab.com/swgoh-tools/swgoh-comlink:latest
```

If the port from the example above (3200) is already in use in your environment, you can expose the service on a different port by changing the first port number, which is the external port that the internal port maps to.

The `-d` option instructs docker to run as a daemon, and `--restart always` makes it so that the container will always start with docker / restart if it crashes.

If you are going to be running other services from the swgoh-tools projects and want them to be able to talk to each other directly on the same network, it's convenient to create a network for them such as `docker network create swgoh-comlink`.  This way they can address each other using the service name and internal ports, such as `http://swgoh-comlink:3000` rather than using the public IP address of your host, such as `http://192.168.1.100:3200`.

<br />

## Documentation
### Built in documentation
There is an openapi.json file and Redoc UI interface (api-docs) served from the service that can be accessed from a web browser at [http://localhost:3000/](http://localhost:3000/) where 3000 is the port number you have it set to. They both contain the same information discussing the endpoints and schemas the api has. 

### Additional documentation
Detailed information about the returned data, examples of using it, and ways to parse it can be found on these wiki pages:
- [Game Data](Game-Data)
- [Player Data](Player-Data)
- [Guild Data](Guild-Data)

<br />

## Endpoints
### /enums
Returns an object containing all of the game data enums.\
**Request Method:** GET

<br />

### /metadata
Returns the metadata for the game.\
**Request Method:** POST

##### Parameters
**`payload`** *Object* | Optional\
The object containing request information. Contains clientSpecs.

**`payload.clientSpecs`** *Object* | Optional\
The object containing client specifications to return the metadata for. Contains: platform, bundleId, externalVersion, internalVersion, region.

**`payload.clientSpecs.platform`** *String* | Optional\
The device platform.

**`payload.clientSpecs.bundleId`** *String* | Optional\
The bundle ID.

**`payload.clientSpecs.externalVersion`** *String* | Optional\
The external version.

**`payload.clientSpecs.internalVersion`** *String* | Optional\
The internal version.

**`payload.clientSpecs.region`** *String* | Optional\
The region.

**`enums`** *Boolean* | Optional\
Indicates if the data should be returned using the enum values instead of assigned integers.

##### Request Body Example
```json
{
  "payload": {
    "clientSpecs": {
      "platform": "Android",
      "bundleId": "string",
      "externalVersion": "string",
      "internalVersion": "string",
      "region": "string"
    }
  },
  "enums": false
}
```

<br />

### /localization
Returns multiple objects containing values for names and descriptions for several different languages.\
**Request Method:** POST
##### Parameters
**`payload`** *Object*\
The object containing request information. Contains id.

**`payload.id`** *String*\
The localization version being requested. The latest localization version will always be found in the metadata endpoint in the key "latestLocalizationBundleVersion".

**`unzip`** *Boolean*\
Indicates if you want the data should be returned as a zipped file.

**`enums`** *Boolean* | Optional\
Indicates if the data should be returned using the enum values instead of assigned integers.

##### Request Body Example
```json
{
  "payload": {
    "id": "AfjAusw7RraFX011_Kwi2Q"
  },
  "unzip": true
}
```

<br />

### /data
Returns multiple objects containing various different game data. The data can be returned in one large request or in multiple small requests.\
**Request Method:** POST

##### Parameters
**`payload`** *Object*\
The object containing request information. Contains version, includePveUnits and requestSegment.

**`payload.version`** *String*\
The game data version being requested. The latest game version will always be found in the metadata endpoint in the key "latestGamedataVersion".

**`payload.includePveUnits`** *Boolean*\
Specifies whether you want the game data to include NPC unit information. Currently this option only affects the NPC information found within the *units* object.

**`payload.requestSegment`** *Integer*\
Used to indicate if you want all of the data at once or to request it in pieces. For detailed information on the returned data see the [Game Data](Game-Data) page.
>`0` = All data, 200+ MB\
>`1` = Partial data A, about 50 MB\
>`2` = Partial data B, about 50 MB\
>`3` = Partial data C, 80+ MB, 50+ MB with includePveUnits: false\
>`4` = Partial data D, 25+ MB

**`enums`** *Boolean*\
Indicates if the data should be returned using the enum values instead of assigned integers.

##### Request Body Example
```json
{
 "payload": {
    "version": "0.28.6:benKkOetTsaMZVWKY4E-LA",
    "includePveUnits": true,
    "requestSegment": 0
 },
 "enums": false
}
```

<br />

### /player
Returns a players profile including roster.\
**Request Method:** POST

##### Parameters
**`payload`** *Object*\
The object containing request information. Contains allyCode and/or playerId.

**`payload.allyCode`** *String*\
The ally code of the player you want the profile of.

**`payload.playerId`** *String* | Optional\
The player ID of the player you want the profile of.

**`enums`** *Boolean*\
Indicates if the data should be returned using the enum values instead of assigned integers.

##### Request Body Example
```json
{
  "payload": {
    "allyCode": "596966614"
  },
  "enums": false
}
```

<br />

### /playerArena
Returns only a players arena profile. Includes Squad Arena, Fleet Arena, and Grand Arena.\
**Request Method:** POST

##### Parameters
**`payload`** *Object*\
The object containing request information. Contains allyCode and/or playerId.

**`payload.allyCode`** *String*\
The ally code of the player you want the profile of.

**`payload.playerId`** *String* | Optional\
The player ID of the player you want the profile of.

**`enums`** *Boolean*\
Indicates if the data should be returned using the enum values instead of assigned integers.

##### Request Body Example
```json
{
  "payload": {
    "allyCode": "596966614"
  },
  "enums": false
}
```

<br />

## Testing
### Postman
To test using [Postman](https://www.postman.com/) you will need to first have Comlink running.

Within Postman choose to create a new request. In the address bar put `http://localhost:3000/` followed by the endpoint you want to test. The above [endpoint](Getting-Started#endpoints) documentation will indicate if you should choose POST or GET for the request. You will also find examples of the request body that you can copy and paste directly to Postman. 

In Postman under the address bar select `Body`, then select the `raw` option and change the type in the dropdown menu at the end to `JSON`. From there you will just paste the request body directly as is into the textbox.

If the request is too large for your system to process within Postman, instead of choosing `Send`, click the down arrow next to it and select `Send and Download`. This will place it on your hard drive and you can try opening it with a different application that can handle the file size.