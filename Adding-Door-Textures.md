← [[Better Doors]]

### See the bottom of the page for an example content pack you can download to see how this actually works

# Table of Contents
- [Introduction](#introduction)
- [manifest.json](#manifestjson)
- [content.json](#contentjson)
- [Door images](#door-images)

## Introduction
In order to add door textures that map modders can use in their maps you need to create a [content pack](https://stardewvalleywiki.com/Modding:Content_packs) for Better Doors.

This is almost exactly like making one for Content Patcher, except the format of the `content.json` is different and you have to make the `manifest.json` a little different.

## manifest.json
Your manifest.json should look something like this
```js
{
  "Name": "<Your Project Name>",
  "Author": "<your name>",
  "Version": "1.0.0",
  "Description": "<One or two sentences about the mod.>",
  "UniqueID": "<YourName.YourProjectName>",
  "MinimumApiVersion": "2.10.0",
  "UpdateKeys": [],
  "ContentPackFor": {
    "UniqueID": "cat.betterdoors",
    "MinimumVersion": "1.0.0"
  }
}
```
Change everything inside the `<>` (and remove the `<>` once you've changed it) but leave everything else as is. See https://stardewvalleywiki.com/Modding:Modder_Guide/APIs/Manifest for more info.

## content.json
Your content.json should look something like this:
```js
{
  "Version": "1.0",
  "Doors": [
    {
      "ImageFilePath": "assets/coolDoors.png",
      "TopLeftTileIndex": 0,
      "Name": "coolDoor1"
    },
    {
      "ImageFilePath": "assets/coolDoors.png",
      "TopLeftTileIndex": 4,
      "Name": "coolDoor2"
    },
    {
      "ImageFilePath": "assets/spookyDoors.png",
      "TopLeftTileIndex": 0,
      "Name": "spookyDoor"
    }
  ]
}
```
Leave the version as is and add a `{}` block following the above format for every door you want to add. Here's how the block works:

| Field            | Description                                                                         |
|------------------|-------------------------------------------------------------------------------------|
| ImageFilePath    | The relative path to the image holding the door texture.                            |
| TopLeftTileIndex | The tile index of the top left tile in the door animation. If you have multiple doors in the same image, this is how you distinguish where they are. Tile indexes start from 0 and go left to right, top down. Each tile is 16x16 tall. For example, if your door starts at pixel position x: 64, y:0 then the tile index is 3. |
| Name             | The name of the door map modders will use. Can't have spaces.                       |

## Door images

The doors you draw have to follow the format of the door images in game. Here's what that looks like:

[[https://i.imgur.com/Tv4jbHK.png]]

The animation is composed of four frames. Each frame is 3 tiles tall and 1 tile wide. Each tile needs to be 16x16 pixels. If you want an example door to draw from, see the example content pack below.