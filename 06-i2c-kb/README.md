<h1> I2C Protocol </h1>

In the <a href="../05-lcd-message/">last post</a>, we finished up some cool work with the 1602 LCD module. In this post, we move on to talking to another little device.

<h2> Card KB </h2>

I recently saw that the company M5Stack has a product called a <a href="https://shop.m5stack.com/products/cardkb-mini-keyboard-programmable-unit-v1-1-mega8a?srsltid=AY6E961HFDMnW-E0Bf3fKhqIJNBV2njzw58SXvMeBTKtxJtlEaGzUebz">Card KB</a>, basically a little keyboard that is the size of a standard credit card. When I saw it, I knew it fit into my whole idea for Pocket Forth.

Now, here is what the thing looks like in person:

![Card KB](./img/cardkb.jpeg)

It just has this 4-wire connector thing. I honestly haven't seen one of those before. I did some research, and this connector is called a "grove port", and it is supposed to be used to perform something called "I2C communication", which I had never heard of.

<h2> Learning I2C </h2>

In order to learn about I2C, I went to YouTube and found this awesome <a href="https://www.youtube.com/watch?v=CAvawEcxoPU">video</a>.

Okay, starting from the top, I2C is a protocol meant for multiple devices to be able to talk over a common bus that uses just two wires. Those wires are SDA, the data wire, and SCL, the clock wire. Both wires start high, and when a device wants to use the bus, they pull SDA and then SCL low. This means that device now owns the bus.

Once a device owns the bus, they need to send the address of the device on the bus that they want to communicate with. The address is 7 bits and is sent most significant bit first. That means that, if the address of the device is 0x5e, then the first bit sent will be a 1, not a 0.

In order to send bits, the SDA line must be transitioned outside of the clock being high. So, the normal cycle is to first grab the bus by pulling SDA and SCL low. Then, set SDA to be either high or low, and then release SCL back to high then grab it back to low. Rinse and repeat for each bit.

After sending the address, the bus controller then needs to send a single bit indicating whether or not it wants to read from or write to the addressed device. A 1 represents a read and a 0 represents a write. After these 8 bits (7 address + 1 operation), the addressed device will then either respond on the bus with an ACK (acknowledgement) by pulling SDA low (0), or a NACK (not acknowledged) by leaving it high (1).

Depending on the requested operation and the ACK response, the bus controller will either then send data to the addressed device or it will read data from it. In either case, it is the device controlling SCL. On writes, it will control the SDA value on high clock cycles. On reads, it will leave SCL high for the addressed device to pull low, and it will read SDA within the high cycle of SCL.

In the video, you can then see the stop operation of transitioning SDA within a high SCL cycle, indicating the end of the transmission.

The cool thing here is that I2C is just a protocol, but it does not specify what the data sent between devices means. It is also a protocol where any device can grab the bus and request other devices on the bus do stuff.

This was just a high level look at I2C, but now we will get into actually using it to talk to this Card KB.

<h2> Plugging in the Card KB </h2>

If we are going to use I2C, we are going to need to plug everything in. The first step of that is to figure out what the colors on the grove connector cable mean. I ended up finding that out on this page: https://docs.m5stack.com/en/unit/Unit_CardKB_v1.1. That link is actually most of the "documentation" for the Card KB besides what I found here: https://github.com/m5stack/M5-ProductExampleCodes/tree/master/Unit/CARDKB. Anyways, the important thing to pull out is this:

![Cable Color Meaning](./img/cable-colors.png)

So, we just plug the red and black into power and ground, then yellow into SDA and white into SCL. To find SDA and SCL, I consulted the diagram:

![Pin Diagram](./img/i2c-pin-diagram.png)

Great, so we know where to plug in the cables. We can also note that SCL is on port D, pin 0 and that SDA is on port D, pin 1. We will use that information later. Here is the Card KB plugged into the Arduino:

![Card KB Plugged In](./img/plugged-in.jpeg)

Now that it is plugged in, we need to talk to it.

<h2> Talking to the Card KB </h2>

To talk to the Card KB, we pretty much just need to implement the I2C protocol that we learned about earlier. The first thing we need to do is make sure that SCL and SDA are default high. We can do that by reading the pins after a fresh restart of the board:

```
$29 c@ #1 #0 lshift and .
$29 c@ #1 #1 lshift and .
```

![Pin Check](./img/voltage-check.png)

Looks like they are both high. Now, before pulling them low, we need to be careful with SDA. This is because we will specifically be "releasing" SDA rather than driving it high and low. We don't want to drive SDA high when the Card KB is trying to pull it low. To do this, we will set PD1 as OUTPUT LOW to "grab" it or pull it low, and then set it as INPUT LOW to "release" it back to high. To initialize SCL and SDA, we set both of them as OUTPUT LOW:

```
: sda_init ( -- )
    sda ddrd mset
    sda portd mclr
;

: scl_init ( -- )
    scl ddrd mset
    scl portd mclr
;
```

This whole program and the constants used are defined in <a href="./scripts/cardkb-software-impl.txt">./scripts/cardkb-software-impl.txt</a>.

So, by initializing the pins, we have "grabbed" the bus and pulled it low. We can combine those into a single word:

```
: i2c_grab_bus ( -- )
    sda_init
    scl_init
;
```

The next thing we need to do is send an address of the device we want to talk to. In this case, we want to talk to the Card KB (it is the only thing on the bus besides us). To find the address, we can see it <a href="https://docs.m5stack.com/en/unit/Unit_CardKB_v1.1#:~:text=I2C%20Communication%20%400x5F">here</a> on the reference page. It is at `0x5F` or `0b01011111`. The addresses in I2C are only 7 bits, so it is shortened to just `0b1011111`.

This means our full message we want to send is the address, then the read bit. After that, all we will do is read. Our starter message will be `0b10111111`.

To send this message, we will define a clock cycling word that will release and grab the SCL clock. We will then define a SDA grab and SDA release word that utilize them:

```
: scl_cycle ( -- )
    scl portd mset
    50 ms
    scl portd mclr
;

: sda_release ( -- )
    sda ddrd mclr
    scl_cycle
;

: sda_grab ( -- )
    sda ddrd mset
    scl_cycle
;
```

Using these, we can craft our read request message:

```
: i2c_read_req ( -- )
    sda_release
    sda_grab
    sda_release
    sda_release
    sda_release
    sda_release
    sda_release
    sda_release
;
```

This will carry out the process of sending the message we came up with over the bus. Now, all we need to do is read what the Card KB sends back. I created the below function to release SCL high, read SDA, then grab SCL low again:

```
: i2c_read ( -- )
    scl portd mset
    50 ms
    bin pind c@ sda and .
    scl portd mclr
;
```

Now, during the whole process, I held down the 'a' key on the keyboard. I first run `i2c_grab_bus`, then `i2c_read_req`. After that, I can do a `i2c_read` and see that the Card KB ACKs with a 0. I then did another eight `i2c_read` calls to get the data from it:

![First I2C Comms](./img/first-i2c-comms.png)

So, we can actually see that the Card KB ACKs with a zero, then sends 8 bits (a byte) of data: `0b01100001`. In hex, this is 0x61, which corresponds to an ASCII `a`. Awesome! We got the letter `a` that had been pressed on the keyboard!

<h2> A Better Way </h2>

This method of I2C communication is cool, but it has a huge limitation: how would we use this keyboard with the Arduino while doing other processing? Our current method requires us to run our program in order to talk with the keyboard. If we were going to continue, our program would be continuously polling the Card KB with read requests to get data from it, leaving no other room for processing it. That would leave the Arduino as a full-time keyboard reader...

However, there is a better way, and it lies in five registers that control a module on the Arduino board called the 2-wire Serial Interface, or the TWI. It's technical specifications reside within section 24 of the Arduino datasheet, and I will be adding on to this blog post with more info about that as I figure it out!


