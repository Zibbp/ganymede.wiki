# Application Settings

## Options

#### Registration Enabled

Whether registration is enabled on the server.

#### Webhook URL

A webhook URL to receive success and error notifications. The webhook being sent follows a "standard" webhook specification sending an HTTP POST request with two data fields of `username` and `content`.

#### Video Convert FFmpeg Parameters

After the VOD video is downloaded for both a VOD and livestream, optional ffmpeg parameters can be supplied to post process the video. When editing the ffmpeg parameters **do not** supply the input and output portion of the ffmpeg command, only the "middle" parameters. All parameters must be separated by a space like a normal ffmpeg command.

##### Example ffmpeg params

Setting a CRF quality parameter.
```
-c:v libx264 -crf 25 -c:a copy
```

##### Notes
* GPU support is not included (submit a PR if that is something you need).
* Modifying the ffmpeg params will significantly increase the processing time of a VOD.
* H265 is not supported by many browsers (at the time of writing). https://caniuse.com/hevc
* If you care about archiving VODs and preserving quality I would not use any quality altering parameters as the streamer's OBS already destroys the video quality.
* If you really want to compress the video file I would use AV1 as codec support is [growing](https://caniuse.com/av1), do note this will take a significant amount of time using CPU only.

#### Chat Render Parameters

Chat render parameters can be altered. Similar to the ffmpeg parameters **do not** supply any input or output portions, only the arguments. Reference the [TwitchDownloaderCLI Docs](https://github.com/lay295/TwitchDownloader/tree/master/TwitchDownloaderCLI#arguments-for-mode-chatrender) for all available chat render params.

##### Notes
* The only font installed in the container is `Inter`, the same as Twitch's font.
* The chat looks best setting the height to your display's height. 
* I suggest downloading the desktop version of [TwitchDownloader](https://github.com/lay295/TwitchDownloader) and fine tuning your parameters there.
