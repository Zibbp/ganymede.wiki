# File Structure

Saved VOD files are meant to be useable without Ganymede and outlast Ganymede's lifetime. 

Every VOD is stored in a folder under the channel's login name (usually a lowercase username). The VOD folder has a name structure of `${EXT_ID}_${UUID}`. EXT_ID is the Platform's VOD ID, and UUID is Ganymede's internal ID. All VOD files such as thumbnails, video, etc. have a naming schema of `${EXT_ID}-type.ext`. Example being `1050818765-video.mp4`.

All VOD information is stored in the `*.info.json` file.

```
vods/
├── staysafetv/
│   └── 1208897020_1c54374c-0836-11ed-b7c5-0242ac140002/
│       ├── 1208897020-chat.json
│       ├── 1208897020-chat.mp4
│       ├── 1208897020-info.json
│       ├── 1208897020-thumbnail.jpg
│       ├── 1208897020-web_thumbnail.jpg
│       └── 1208897020-video.mp4
├── asmongold/
│   └── 1050818765_284e53e9-0836-11ed-b7c5-0242ac140002/
│       ├── 1050818765-chat.json
│       ├── 1050818765-chat.mp4
│       ├── 1050818765-info.json
│       ├── 1050818765-thumbnail.jpg
│       ├── 1050818765-web_thumbnail.jpg
│       └── 1050818765-video.mp4
├── mizkif
└── zibbp
```