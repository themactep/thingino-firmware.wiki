# Integration Guide: Configuring Thingino Camera with Frigate and go2rtc

This guide explains how to set up the Thingino open-source camera firmware to work with Frigate and go2rtc.

## Prerequisites

1. Thingino Camera Firmware: Ensure the firmware is flashed.
1. Frigate: Installed and operational.
1. go2rtc: Installed as part of the Frigate setup (or as a standalone service).
1. Network access to your Thingino camera. (Replace IP addresses and credentials as necessary.)

## Configure go2rtc
Add the RTSP streams to your go2rtc configuration, replacing the `[CAMERA_IP]` with that of your camera and the `cam1` stream name with whatever is appropriate. Example configuration:

```
go2rtc:
  streams:
    cam1:
      - ffmpeg:#input=-timeout 15000000 -i rtsp://thingino:thingino@[CAMERA_IP]/ch0
      - "ffmpeg:cam1#audio=opus"
    cam1_sub:
      - ffmpeg:#input=-timeout 15000000 -i rtsp://thingino:thingino@[CAMERA_IP]/ch1
```

- cam1: Points to the primary RTSP stream (ch0) and provides a stream copy with the OPUS codec for WebRTC.
- cam1_sub: Points to the substream (ch1).
- The default timeout of 5 seconds is not sufficient so 15 seconds is suggested instead. Increase the timeout parameter to ensure reliable connectivity for environments with variable network performance.
- If you want audio, navigate to to Settings > Streamer > Audio in Thingino's WebUI and set the codec to AAC.
  - Frigate requires the audio to be encoded in this way for video and audio recording playback.
  - You should confirm audio is AAC. (e.g. `ffplay -rtsp_transport tcp rtsp://thingino:thingino@[CAMERA_IP]/ch0` )

## Configure Frigate to Use go2rtc Streams
Edit the Frigate configuration file (frigate.yml) to link the go2rtc streams:

```
cameras:
  cam1:
    enabled: true
    ffmpeg:
      output_args:
        record: preset-record-generic-audio-copy
      inputs:
        - path: rtsp://127.0.0.1:8554/cam1?timeout=15
          input_args: preset-rtsp-restream-low-latency
          roles:
            - record
        - path: rtsp://127.0.0.1:8554/cam1_sub?timeout=15
          input_args: preset-rtsp-restream-low-latency
          roles:
            - detect
            - audio
    live:
      stream_name: cam1
```

- Define your roles for each stream:
   - record: For video and audio recording.
   - detect: For motion detection and analytics.
   - audio: For audio detection.
- The `preset-record-generic-audio-copy` output argument is used to retain AAC audio for recordings.

## Test and Verify Configuration
1. Restart the go2rtc and Frigate services.
1. Open the Frigate Web UI and verify:
   - Both streams are displayed correctly.
   - Audio is functioning in the live view and recordings if desired.
1. Use logs to check for errors like timeouts or audio codec mismatches.

## Optional: Advanced Features
### Optimize Connectivity

- Increase timeout values if you encounter connectivity issues with the Thingino camera.
- Consider switching to ethernet where available to improve connectivity.
- Switch your ffmpeg input arguments from `preset-rtsp-restream-low-latency` to `preset-rtsp-restream` if your connectivity is not stable.

### WebRTC
WebRTC is an optional protocol that offers lower latency and can unlock advanced features such as two-way audio. You will need to choose which combination of audio codecs to use by consulting with go2rtc's [codec table.](https://github.com/AlexxIT/go2rtc?tab=readme-ov-file#codecs-madness) See [Frigate's documentation](https://docs.frigate.video/configuration/live#webrtc-extra-configuration) for more information.

Here is an example of a camera outputting OPUS audio for WebRTC and AAC for Frigate recording playback:

```
go2rtc:
  streams:
    cam1:
      - ffmpeg:rtsp://thingino:thingino@[CAMERA_IP]/ch0
      - ffmpeg:cam1#audio=opus

  webrtc:
    candidates:
      - [GO2RTC_IP]:8555
      - stun:8555
```
### Two-way audio

Frigate supports two way audio via the use of WebRTC. Ensure it's set up properly per the instructions above and note you may need HTTPS access to your Frigate instance since [some browsers are known to block microphone inputs on HTTP connections.](https://stackoverflow.com/questions/52759992/how-to-access-camera-and-microphone-in-chrome-without-https)

First, we're going to have your camera listen on a `[PORT]` of your choosing for an incoming audio stream. The easiest way I've found to do this is by creating a script called `run.sh` on a mounted SD and `chmod +x` it. It will automatically run the following on startup:

```
sleep 30 # Give the camera time to finish booting
nc -ll -p [PORT] -e iac -s # Listen on [PORT] and pipe to iac
```

We need to edit the file /etc/iad.json to confirm the `[SAMPLE_RATE]` for your audio as you may have to adjust it. You can test this by running the following ffmpeg command on a remote machine with different sample rates until you get clear audio from your camera:

```
ffmpeg -re -i https://wpr-ice.streamguys1.com/wpr-ideas-mp3-64 -f s16le -ac 1 -ar [SAMPLE RATE] tcp://[CAMERA IP]:[PORT]
```

Now we configure go2rtc to have a backchannel. We can do this by using an [exec source](https://github.com/AlexxIT/go2rtc/tree/master?tab=readme-ov-file#source-exec) with a pipe transport. Here's an example configuration:

```
go2rtc:
  streams:
    cam1:
      - ffmpeg:rtsp://thingino:thingino@[CAMERA_IP]/ch0
      - ffmpeg:cam1#audio=opus
      - exec:/usr/lib/ffmpeg/7.0/bin/ffmpeg -f alaw -ar 8000 -ac 1 -i pipe:0 -f s16le -ar [SAMPLE_RATE] -ac 1 tcp://[CAMERA_IP]:[AUDIO_PORT]#backchannel=1
      # The explicit path to the ffmpeg binary shouldn't be necessary but I couldn't get it to work otherwise
```

A microphone icon should now appear in your Frigate camera view.

### Integrate with Scrypted for HKSV

- Use Scrypted to bridge Frigate feeds to HomeKit Secure Video (HKSV).
   1. Note the go2rtc IP address and name of each go2rtc camera and register in Scripted as a RTSP Camera Plugin:
      1. Main RTSP Stream URL: `rtsp://[GO2RTC_IP]:8554/cam1`
      1. Substream RTSP Stream URL: `rtsp://[GO2RTC_IP]:8554/cam1_sub`
- [Dummy MQTT switches](https://www.reddit.com/r/Scrypted/comments/ycmyyv/how_do_i_add_motion_sensor_trigger_via_mqtt/) can be configured in Scrypted to listen to Frigate MQTT motion events.
- Adjust the sensor and fps to match a [HKSV supported frame rate](https://github.com/Supereg/secure-video-specification).
