<h1> Pi Pico </h1>

So far, we have been getting well acquainted with the Arduino Mega 2560. The ATmega16U2 chip on the third revision of the development board has been around since late 2011, and is based on an 8-bit architecture. It is a tried and true board that has been used in countless projects by developers who can't get enough pins for their magnificent projects.

I have loved learning about my Arduino through the power of FlashForth, and I do not intend to say goodbye to it forever-- it will be back in later blog posts. I am, however, going to introduce a new chip that I am excited to learn about.

<h2> Welcoming a New Board </h2>

Here it is:

![Pi Pico 2 W](./img/pi-pico-2-w.jpeg)

The Pi Pico. This one specifically is a Pi Pico 2 W, so it has a newer RP2350 chip and wireless capability. It is a much smaller board than the Arduino Mega, but don't let its size fool you-- it packs a big punch. More specifically, the Pico is based on the much more modern 32-bit ARM Cortex-M33 architecture. It also has 520 KB of SRAM compared to the Arduino's 8 KB, 4 MB of flash storage compared to 256 KB, and operates at 150 MHz compared to just 16 MHz on the Arduino. The Pico also has dedicated DMA controllers (more on that later), while the Arduino has none. Obviously, the Pico is in a different league compared to the Arduino.

<h2> Figuring Out Firmware </h2>

As can be seen in the picture, this board has a micro USB connection. When I plug it into my computer, I see a mounted external drive on my system:

![Pico File Mount](./img/pico-file-mount.png)

Some quick research indicates that this Pico is actually defaulting to BOOTSEL mode because it has no valid firmware on it. This makes sense as I got it new without any firmware. To enter this mode when there is valid firmware on the chip, we would just press and hold the white `BOOTSEL` button on the board while plugging it in until we see the mount pop up on our computer.

To actually flash firmware onto this Pico, we need to place a valid `UF2` file into the folder, and then it will automatically flash it. Now, if you know me, then you know I am not just going to install any old vanilla firmware. No, I am going to install a Forth, specifically `zeptoforth`. I have heard good things about it, and it sounds perfect for our Pi Pico 2 W.

To get the firmware, I downloaded the latest release tarball from here: https://github.com/tabemann/zeptoforth/releases

Then, I grabbed the UF2 file named `zeptoforth_full_usb-1.17.2.2` from `zeptoforth-x.x.x.x/bin/x.x.x.x/rp2350` and put it in the mounted folder (make sure to use the USB version so that zeptoforth works over serial USB). When I did that, the Pico went ahead and unmounted itself to install the new firmware. This process is way easier than the Arduino!

Then, I pulled out good old `ff-shell` and saw this:

![Hello Pico](./img/hello-pico.png)

Dang, that was easy!

<h2> First Look at Zeptoforth </h2>

So, out of the box, `zeptoforth` looks sort of familiar. We can do the basic stack math we first tried with `flashforth`:

![Zeptoforth Basic Math Test](./img/zepto-math-test.png)

If you go ahead and type "words" to see the wordlist, you will see *significantly* more words than what we had with FlashForth. This actually reveals what is probably the biggest difference between `zeptoforth` and `flashforth`: **size**. `flashforth` is 25.1 KB in size; `zeptoforth` (the full USB firmware we are using) is *2.1 MB*. This difference is mostly attributable to the fact that we are using the full version of the firmware that comes with a bunch of precompiled stuff in the wordlist. If we didn't want all that, we could use the smaller kernel version.

However, we have a lot more resources to work with on this Pico, and so I don't mind using a larger firmware. The Pico also differs from the Arduino in the fact that the Pico is a dual-core preemptive design versus the Arduino being a single core cooperative design. We felt the pains of having to deal with `pause` when working with `key` in `flashforth` so that we could do multiple things at once. Doing this sort of thing should be easier in `zeptoforth`.

<h2> Better Serial </h2>

When using `ff-shell` with `zeptoforth`, I also ran into some issues like weird characters or not being able to scroll. Luckily, `zeptoforth` has its own serial interface that is hosted on the web at https://tabemann.github.io/zeptocomjs/zeptocom.html. I ended up having to use Chrome to make it work (usually I use Firefox). You can also clone the `zeptocomjs` project (https://github.com/tabemann/zeptocomjs) and then locally run a basic HTTP server (like with `python3 -m http.server`) to do the same thing (you will still need Chrome to access serial ports).

<h2> Helpful Documentation </h2>

In preparation for getting started with using the Pico, I found useful documentation at https://pip-assets.raspberrypi.com/categories/1005-raspberry-pi-pico-2/documents/RP-008299-DS-3-pico-2-datasheet.pdf that contains pinout information and https://pip-assets.raspberrypi.com/categories/1214-rp2350/documents/RP-008373-DS-4-rp2350-datasheet.pdf that has all the information about how the RP2350 works.

The *most* useful documentation I have found actually is included in the `zeptoforth` release package that I downloaded in the `docs` folder. I hosted a simple Python HTTP server in that folder and I can see that it will actually be pretty straightforward to drive pins:

![Zeptoforth Documentation](./img/zepto-docs.png)

This feels like stuff that was a lot harder in `flashforth`!

<h2> Quick LED Control </h2>

So, according to the docs, we should be able to get an external LED to light up using the GPIO pins of the board. There is an onboard LED, but it is controlled by the wireless chip, so we will not use it right now. I went ahead and set up a quick circuit that connects an LED with pin 15 of the Pico like so:

![Simple Circuit Setup](./img/simple-circuit-setup.jpg)

According to the docs, words in `zeptoforth` are in namespaces. So, we can either enter a namespace using `import <module>` or we can use `module::word`. I will import the `pin` namespace and then set pin 15 as an output and to high like so:

```
import pin
15 output-pin
high 15 pin!
```

Now, if we look at our circuit:

![LED Light Up](./img/led-on.jpeg)

Nice! The LED turns on!

<h2> Conclusion </h2>

In this post, I quickly got acquainted with `zeptoforth` on my Pi Pico 2 W. This thing is sort of *daunting* in how it just has so many more features than `flashforth`. I have some ideas for projects with it like controlling a TFT screen and trying to use the onboard wireless chip. These upcoming blogs will likely follow a similar route to what I did with the Arduino where I will see if I can find technical documentation and learn how to output voltage on pins. This is going to be a lot, but it will be super fun!

