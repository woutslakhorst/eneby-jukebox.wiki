# Configure Mopidy to use Bluetooth

This setup routes the audio to a bluetooth device.

todo: https://github.com/bablokb/pi-btaudio << works!!

## Install

Bluealsa needs to be installed:

```
sudo apt-get install bluealsa
```

## Pair

```
sudo bluetoothctl
```

```
scan on/off
```

```
pair FC:58:FA:BF:54:1A
```

check https://www.raspberrypi.org/forums/viewtopic.php?t=214373

## Configure

Add the following to `/etc/asound.conf`:

```
pcm.!default {
    type asym
    capture.pcm "mic"
    playback.pcm "speaker"
}

pcm.mic {
    type plug
    slave {
        pcm "hw:1,0"
    }
}

pcm.speaker {
    type plug
    slave.pcm {
        type bluealsa
        device "BLUETOOTH_SPEAKER_PHYSICAL_ADDRESS"
        profile "a2dp"
    }
}
```

Replace `BLUETOOTH_SPEAKER_PHYSICAL_ADDRESS` with the correct physical address.