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

This whole program and the constants used are defined in <a href="./scripts/cardkb-software-impl.txt">`./scripts/cardkb-software-impl.txt`</a>.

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

<h2> Touching Up the Code </h2>

I have a few issues in the above code.  First, I am not using the same grab/release for SCL. That is easy to fix:

```
: scl_grab ( -- )
    scl ddrd mset
;

: scl_release ( -- )
    scl ddrd mclr
;
```

Then, I also coupled cycling SCL with grabbing/releasing SDA. I decided to separate that out and then rewrite `i2c_read_req`:

```
: i2c_read_req ( -- )
    sda_release
    scl_cycle
    sda_grab
    scl_cycle
    sda_release
    scl_cycle
    sda_release
    scl_cycle
    sda_release
    scl_cycle
    sda_release
    scl_cycle
    sda_release
    scl_cycle
    sda_release
    scl_cycle
;
```

I also decided to write a function to read the ACK bit, returning 0 for false and -1 (`0xFF`) for true:

```
: i2c_read_ack ( -- u )
    scl_release
    10 ms
    pind c@ sda and
    scl_grab
    0=
;
```

The last thing I forgot was to send the STOP signal. From our learning, we know STOP is when we transition SDA within an SCL clock cycle. So, we can grab SDA to make sure it is low, then release SCL to open the clock cycle, then release SDA within that opening, which will STOP the I2C frame. Here that is in code:

```
: i2c_stop ( -- )
    sda_grab
    scl_release
    10 ms
    sda_release
    10 ms
;
```

We can now take all of our functions and put them in one nice and self-contained function:

```
: i2c_test ( -- u flag )
    i2c_grab_bus
    i2c_read_req
    i2c_read_ack
    if
        i2c_read_byte
        -1
    else
        0
        0
    then
    i2c_stop
;
```

In action, I can use this function to read all the keypresses on my Card KB:

![Reading Key Presses in Software](./img/key-press-read-test.png)

An interesting note here is that, when we read, we only get the byte for the key that was pressed most recently. There is no buffering. For example, if we pressed `a`, `b`, `c`, `d`, then perform a read, we will only read `d`. Subsequent reads with no key presses will just return `0`. Also, it can be seen that the Card KB pretty much always ACKs read requests, but an ACK doesn't mean a key was pressed. A non-zero byte returned means a key was pressed.

<h2> A Better Way </h2>

This method of I2C communication is cool, but it has a huge limitation: how would we use this keyboard with the Arduino while doing other processing? Our current method requires us to run our program in order to talk with the keyboard. If we were going to continue, our program would be continuously polling the Card KB with read requests to get data from it, leaving no other room for processing it. That would leave the Arduino as a full-time keyboard reader...

However, there is a better way, and it lies in five registers that control a module on the Arduino board called the 2-wire Serial Interface, or the TWI. It's technical specifications reside within section 24 of the Arduino datasheet. Here is a top-level diagram that shows the module:

![TWI Diagram](./img/twi-diagram.png)

The bolded boxes are the registers that we can interact with to use this module. Below are the function and address of each register:
  
- TWBR: `0xb8`, **Bit Rate Register**, used to set the SCL clock speed.
- TWSR: `0xb9`, **Status Resister**, used to check for ACK/NACK of message when in transmitting mode, and more generally to indicate the status of the module.
- TWAR: `0xba`, **Address Register**, used to set an address to check against, essentially setting the device address of the Arduino on the I2C bus.
- TWDR: `0xbb`, **Address/Data Shift Register**, contains the address or data bytes to be transmitted, or the address or data bytes
received
- TWCR: `0xbc`, **Control Register**, used to configure how the TWI will operate. Contains TWINT, a single bit that is used for interrupts and allows us to offload I2C to the module and only act when we receive interrupts.

There is also a nice diagram that shows us what a typical interaction with the TWI looks like:

![Typical TWI Interaction](./img/typical-twi-interaction.png)

Based on this diagram, I want to work on step 1, which gives me three questions to work from:

1. Do we need to initialize the TWI? If so, how?
2. What do we write to the TWCR?
3. How do we handle the TWINT interrupt that happens at the end?

To answer question 1, we need to identify registers that are actually needed for our purpose. Later in the datasheet, we can see that the TWI can be put into different modes. The mode we are concerned with is **Master Receiver**, basically, we will act as the master on the I2C bus to get data from the Card KB (like we were doing in software). In this mode, we don't need to worry about TWAR, which is only used in slave modes. We also don't need to worry about initializing TWDR or TWSR as the module will fill those for us to read from later. That leaves only TWBR and TWCR as the registers we need to set.

For TWBR, we need to know what bus speed to target. The Card KB doesn't specify what bus speed it expects, but in the video, we saw that *Standard Mode* for I2C is 100 KHz. There is actually an equation in the documentation that we can use to figure out what to put in TWBR:

![TWBR Equation](./img/twbr-equation.png)

This equation can be rearranged to look like:

![TWBR Equation Rearranged](./img/twbr-eq-reorg.png)

The clock frequency is 16 MHz, so we can plug in the values for the right side of the equation:

```
(16,000,000 / 100,000) - 16 = 144

144 / ( 2 * 4 ^ TWPS)
```

TWPS is a 3-bit value, meaning it can be 0, 1, 2, or 3. Plugging each of those in, we get:

```
TWPS = 0, TWBR = 72
TWPS = 1, TWBR = 18
TWPS = 2, TWBR = 4.5
TWPS = 3, TWBR = 1.125
```

So, TWPS of 2 and 3 won't work, but how do we choose between 0 and 1? Check out this diagram:

![TWSR Register Bits](./img/twsr-reg.png)

So, we know where to set them, but what do we choose? It seems like it could be either one, but we can assume that the TWI always initializes those bits to zero. We can even check with a quick read:

![TWSR Register Read Test](./img/twsr-read-test.png)

It looks like those bits are zero and stay zero. So we can move forward assuming that we will set TWBR to 72.

We also started to get a lead on our second question of what to write to TWCR. We know we want to use Master Receiver mode, and luckily, the documentation tells us how to do that in section 24.7.2:

![TWCR START](./img/twcr-start.png)

So we can write `%10100100` to TWCR to send our first START on the I2C bus. Now, in the next section, we will cover how to answer our third question about interrupts.

<h2> Interrupts </h2>

From my knowledge, interrupts are basically an asynchronous way for a specific event that happens on a computer to interrupt the CPUs execution so that it must handle the specific interrupt.

The system handles interrupts with a table of addresses called interrupt vectors. Basically, when an interrupt happens, the CPU handles it by looking in the table and going to a function that is given at the index of the interrupt in the table. We can actually see the address the interrupt service routine (ISR) for the TWINT is located:

![TWINT ISR](./img/twint-isr.png)

So, we are going to need to create a function that will run when we receive interrupts from the TWI.

Reading the documentation, we will also need to enable the interrupt. By default, the TWI interrupt is ignored and not enabled. We actually have to both set the TWI Interrupt Enable bit in the TWCR along with the Global Interrupt Enable Bit in SREG. Here is the address:

![SREG Address](./img/sreg-addr.png)

In section 24.9.2, it actually says that the TWI Interrupt Flag "is set by the hardware when the TWI has finished its current job and expects application software response". It also says that the TWINT bit in the TWCR must be set so that the TWINT is cleared and the TWI will send the START.

Based on my interpretation, then, here is what we will need to do in order to carry out step one of the process (the START):

1. Write a function to print something and then write its address to `$4e` (for TWI ISR).
2. Write `$48` to the TWBR to set the correct speed (100 KHz)
3. Set bit 7 at address 0x3F (Global Interrupt Enable). This can be done with the `ei` word.
4. Write `%10100101` to TWCR (as given in section 24.7.2), make sure to set TWIE.

I am writing this new script in <a href="./scripts/cardkb-twi.txt">`./scripts/cardkb-twi.txt`</a>

So, I actually learned that you need to use the FlashForth `int!` word to write the interrupt based on interrupt number, not hardware address. So, based on the table, that is `#40`.

Also, interrupt words must end with `;i` instead of `;`.

Okay, so now I have:

```
$b8 constant twbr
$b9 constant twsr
$ba constant twar
$bb constant twdr
$bc constant twcr
$3f constant sreg
#40 constant twint_vec

variable twi_hit

: test_int ( -- )
    #1 twi_hit !
;i

: set_twint_isr ( -- )
    ['] test_int twint_vec int!
;

: set_twbr ( -- )
    $48 twbr c!
;

: set_start_twcr ( -- )
    %10100101 twcr c!
;

: main ( -- )
    #0 twi_hit !
    set_twint_isr
    set_twbr
    ei
    set_start_twcr
    10 ms
    twi_hit @ .
;
```

This script is different from the one in the script directory, it is an earlier version. The 10ms delay is just to give the ISR time to run. When we run the test:

![First ISR Test](./img/first-isr-test.png)

And it works! It looks basic, but the fact that it prints out the `1` means that our ISR successfully was triggered and set the variable.

<h2> Building Out the Interrupt Service Routine </h2>

With our current test, the `twi_hit` variable is checked after a short wait. However, the whole point of the ISR is that we write all of our code there. That means that, instead of the `test_int` word we wrote, we need to write a new word that handles all the possible cases that the TWI will interrupt with.

In practice, this will mean having a big set of conditional blocks or a switch/case block. The conditional will check the status code in the TWSR and then take specific action. It will also need to set the TWINT and TWIE bits again when setting the TWCR.

Luckily, the data sheet provides a table of the possible status codes that we will encounter:

![Master Receiver Status Codes](./img/mr-status-codes.png)

Combining this with the earlier info in section 24.7.2 and in figure 24-10, we can come up with the overview of what we will do for each status code:

- `$8`: Write `$5f` (address of Card KB) + `#1` (to read) -> `%10111111` into the TWDR.
- `$10`: Same as `$8`
- `$38`: Error, retry. Uncommon with only two I2C devices to lose arbitration.
- `$40`: Configure the next receive operation
- `$48`: Error, retry. Potentially limit number of retries
- `$50`: Read data byte from TWDR
- `$58`: Read data byte from TWDR

I went ahead and did that in code:

```
$b8 constant twbr
$b9 constant twsr
$ba constant twar
$bb constant twdr
$bc constant twcr
$3f constant sreg
#40 constant twint_vec

variable twi_error
variable recv_byte

: twi_isr ( -- )
    twsr c@ $f8 and
    dup $08 = if
        \ START sent
        %10111111 twdr c!
        %10000101 twcr c!
    then
    dup $10 = if
        \ START repeat
        %10111111 twdr c!
        %10000101 twcr c!
    then
    dup $38 = if
        \ error
        #1 twi_error !
    then
    dup $40 = if
        \ SLA+R ACK
        \ config recv
        %10000101 twcr c!
    then
    dup $48 = if
        \ SLA+R NACK
        \ issue STOP
        #2 twi_error !
        %10010101 twcr c!
    then
    dup $50 = if
        \ data recv ACK
        twdr c@ recv_byte !
        %10010101 twcr c!
    then
    dup $58 = if
        \ data recv NACK
        twdr c@ recv_byte !
        %10010101 twcr c!
    then
    
    drop
;i

: set_twint_isr ( -- )
    ['] twi_isr twint_vec int!
;

: set_twbr ( -- )
    $48 twbr c!
;

: set_start_twcr ( -- )
    %10100101 twcr c!
;

: twi_init ( -- )
    #0 twi_error !
    set_twint_isr
    set_twbr
    ei
;

: cardkb_start ( -- )
    set_start_twcr
;
```

Now, I just run `twi_init` once, then `cardkb_start` every time I want to read the most recently pressed character from the keyboard! It actually seems to read only a single character and ignore other keypresses until the character is read. Here is it working on my machine:

![TWI Getting Characters](./img/twi-getting-chars.png)

<h2> Full Keyboard Support </h2>

At this point, I want to make it where I can type on the Card KB and have it work just like my keyboard over serial. To do that, I will hook the `'key` and `key?` words with my own words, sort of like I did with `'emit` for the LCD.

First, I will write my `cardkb-key` and `cardkb-key?` functions.

I actually had to go back and fix my ISR. The `$38` status code requires clearing TWINT so that the ISR wouldn't just enter an endless loop.

Anyways, I added this:

```
variable old_key
variable old_key?

: cardkb_key? ( -- flag )
    recv_byte c@ 0= if
        twcr c@ %00110000 and 0= if
            %10100101 twcr c!
        then
    then
    recv_byte c@ 0= 0=
;

: cardkb_key ( -- c )
    begin
        pause
        cardkb_key?
    until
    recv_byte c@
    #0 recv_byte c!

: save_serial ( -- )
    'key  @ old_key  !
    'key? @ old_key? !
;

: mux_key? ( -- flag )
    old_key? @ execute
    cardkb_key?
    or
;

: mux_key ( -- c )
    begin
        pause
        old_key? @ execute if
            old_key @ execute exit
        then
        cardkb_key? if
            cardkb_key exit
        then
    again
;

: cardkb_hook ( -- )
    twi_init
    save_serial
    ['] mux_key? 'key? !
    ['] mux_key  'key  !
;

: cardkb_unhook ( -- )
    old_key? @ 'key? !
    old_key  @ 'key  !
;
```

Nothing crazy! Very similar to how we hooked the `emit` function, we write our own functions to replace `key` and `key?` with. I also made it mux with the serial input so that I could use my serial keyboard or the Card KB.

Now, the full program works! I don't know how to show it here, but when I type characters on the Card KB, they show up on `ff-shell`.

<h2> Bringing It All Together </h2>

So, in blogs 4 and 5, we put together scripts to control the LCD 1602 screen and hook the `emit` function. Now that we have the ability to hook the input, why don't we combine it all? We can upload all of our scripts, then run:

```
lcd_init
lcd_term_on
cardkb_hook
```

![PocketForth Working](./img/pocketforth.gif)

Wow! It doesn't seem like anything impressive, but this result is spectacular to me!

<h2> Conclusion </h2>

In this long post, we figured out the I2C protocol and utilized it to talk to a mini keyboard. We then put it together with our LCD screen to get the full pocket Forth experience.

In the <a href="../07-hello-pico/">next post</a>, I will either rearrange the current board and add a dimmer to make it look nicer, or I will mess with a bunch of other little devices I have got my hands on.