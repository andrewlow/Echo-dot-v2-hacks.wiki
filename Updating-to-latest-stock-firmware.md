As stated in the [Assumptions](https://github.com/andrewlow/Echo-dot-v2-hacks/wiki/Assumptions) the hacks are built to work against the latest (as of October 2023) version of the firmware. This may break in the future if newer firmware is made available.

I was able to find some 'new in box' Echo Dot v2's. This meant they were running a very old firmware. This page walks through the initial setup and update process those units. If you have a previously used echo, you may need to use the [factory reset](https://us.amazon.com/gp/help/customer/display.html?nodeId=GK84VTU42NKF2E8E) process to first get into setup mode.

With the echo plugged into power, it booted an presented a yellow ring. Indicating it was in setup mode.

I installed the Alexa app on my FireHD8 tablet. This is required to initiate the device onto the network. Follow the prompts in the app. Once the echo is located, Alexa should speak that it is connected to the app.

![update-connected](https://github.com/andrewlow/Echo-dot-v2-hacks/assets/2952475/39c2ab29-eb86-43ce-8161-221b67735b55)

On the tablet running the Alexa app, follow the steps to select the wifi network you want the echo to connect to. I found the app to be a bit confusing on this front and stumbled a little here, but the key to remember is we are using the Alexa app to configure the Echo's network.

During the network setup, the tablet running Alexa is connected to a network that the Echo is hosting. Once we complete the network setup, the Echo will stop hosting that network and connect to the one we configured. The tablet will automatically reconnect to your normal wifi network. Once the Echo succeeds in connecting to the network, Alexa will speak to prompt you to continue to configure it - you can safely ignore these prompts and just continue on. Alexa will give up after a while which is just fine (you can even hit mute on the echo)

At this point you have an 'evil smart speaker' on your network. However, it is still running an old firmware.

In the Alexa app, dig into the new echo `Device->Status->About` and you should see the device software version, serial number, and MAC address. My new in box echo showed a version 575215620

![update-version-1](https://github.com/andrewlow/Echo-dot-v2-hacks/assets/2952475/caddd05d-4ebd-43ee-88ad-310f673ea45d)

At this point we can hit mute (if you haven't already) and just wait for the device to update. It won’t take long (my wait was ~30mins) — the Alexa will reach out to d1s31zyz7dcc2d.cloudfront.prod.ota-cloudfront.net and pull down the OTA update. Being on mute and left alone will apparently let it do its logic to perform an update.

As I happened to have the device in front of me, I did notice that after 25mins it rebooted and the spinning cyan circling light ran for some time. [Read here for information on the lights](https://www.amazon.com/gp/help/customer/display.html%3FnodeId%3DGKLDRFT7FP4FZE56). This took a while, at least 10 minutes.

I did see the `Device->Status->About` device software version update to 680767620.

![update-version-2](https://github.com/andrewlow/Echo-dot-v2-hacks/assets/2952475/3beaef43-d048-4987-9df3-7c9081d10b00)

This is not the final version you want, it is apparently an intermediate update needed to get to the final version for my new in box echo. 

More waiting, and another automatic update starts. I lost track of the total time, but it was another 10 or 20 minutes. The device rebooted again on it's own (and this reboot was quicker).

![update-version-3](https://github.com/andrewlow/Echo-dot-v2-hacks/assets/2952475/39f98e4c-1639-42e0-bf74-c3ce36d8eac8)

The device software version now shows as 8087722372 which is the most current firmware version. We are now done and can start the rooting process.



