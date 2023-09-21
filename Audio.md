This page contains some tips and knowledge about using the audio devices on the Echo Dot v2. This includes the microphone, speaker, and mixer.

As noted by Dragon863, the kernel on this devices uses the ALSA sound drivers. This is great, as they are well-known and well-documented.

The file `spy.sh` in his EchoCLI project gives an example of how to capture audio from the microphone into a .wav file:

`tinycap /data/local/tmp/out.wav -D 0 -d 24 -r 16000 -b 24 -c 9 -p 512 -n 5 -t=1 -f`

Looking in `/system/bin`, you will find `tinycap`, `tinyplay`, `tinymix` and `tinypcminfo`. These utilities come from the [tinyalsa](https://github.com/tinyalsa/tinyalsa) project, and will give you access to the speaker, microphone, and mixer. You can also use the devices in `/dev/snd` directly as you would any ALSA devices.

On boot, the Echo runs a different mixer program called `mixer` - you'll need to kill this process in order to use the tinyalsa variants.