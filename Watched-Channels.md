Watched channels allows channels to be monitored for new live streams or videos. Watched channels can be managed at Admin > Watched Channels.

Channels are checked for videos, live streams, and clips on a periodic basis. To force one of these tasks to run visit Admin > Tasks.

## Live Streams
Channels can be watched for live streams and archived as the streams are broadcasted.

Visit Admin > Settings for additional settings applied to live streams such as supplying your Twitch token for ad-free streams or using a proxy.

![{A0D23913-AFF3-427D-8293-A0580C4F840A}](https://github.com/user-attachments/assets/6d901f2e-7b05-4434-b039-e1e93ac69144)


## Channel Videos
Channels can be watched for new videos that are not in Ganymede. This is configurable allowing the archiving of:
- Archives (past live streams)
- Highlights
- Uploads

![{D87394DA-4579-4FEA-9A75-9917EA9B5A0D}](https://github.com/user-attachments/assets/71344432-9263-476e-b833-7b4bb88fb174)

An optional toggle is also available to archive subscriber-only videos if a Twitch token is supplied.

## Channel Clips

Channel clips can be monitored to download the top `number` of clips from the past `interval` days. Clips are sorted by view count so the following example will download the top 5 clips from the past seven days. The logic **will not run again** until seven days have passed, even if you manually start the task. To override this behavior enable the "ignore last checked date" option.

![{336F3559-222A-431D-A60A-FC6E658DA150}](https://github.com/user-attachments/assets/bff8df05-a228-4710-9942-aad42dc46102)



### Advanced

#### Max Video Age

Restrict how old videos can be when archiving.

#### Title Regex

Advanced conditional logic applied to live streams and videos. See the [title regex](https://github.com/Zibbp/ganymede/wiki/Watched-Channel-Title-Regex) page for more information.

#### Categories

Categories can be enforced so that a live stream is streaming in that category or a video has a chapter from that category. This is great if you only care about a specific game.

![{105640DE-DA70-48F7-AF02-D64D3747078B}](https://github.com/user-attachments/assets/c0a11bc2-582a-4779-be5c-695dee36b413)
