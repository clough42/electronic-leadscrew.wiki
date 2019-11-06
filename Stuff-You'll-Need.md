The Clough42 Electronic Leadscrew is designed to be a maker-friendly DIY project.  To assemble it, you will need a few standard components (microcontroller, interface board, display board, and 5V power supply).  You will also need a few components selected specifically for your particular lathe and installation (encoder, servo or stepper, driver and power supply).

# Standard parts
Every installation uses these same parts, regardless of the lathe size, make and model.

| Part | Image | Notes | Sources |
| ---- | :---: | ----- | ------- |
| TI LaunchXL-F280049C | [[https://github.com/clough42/electronic-leadscrew/blob/master/docs/images/Icons200/LaunchPad.jpg]] | Microcontroller that runs the firmware | [Digi-Key](https://www.mouser.com/ProductDetail/Texas-Instruments/LAUNCHXL-F280049C?qs=%2Fha2pyFaduiQ7Z42YDZKD96PoKz5TP7aLzxYK7CP6c0N%252Bf5dH6BILNp2ihENIs9t) <br> [Mouser](https://www.mouser.com/ProductDetail/Texas-Instruments/LAUNCHXL-F280049C?qs=%2Fha2pyFaduiQ7Z42YDZKD96PoKz5TP7aLzxYK7CP6c0N%252Bf5dH6BILNp2ihENIs9t) |
| ELS Boost Interface Board | [[https://github.com/clough42/electronic-leadscrew/blob/master/docs/images/Icons200/ELSBoost.jpg]] | Interface board for connecting everything | clough42.com <br> eBay |
| LED&KEY PC Board | [[https://github.com/clough42/electronic-leadscrew/blob/master/docs/images/Icons200/LEDandKEY.jpg]] | Display and control panel | eBay |
| 5VDC Power Supply | [[https://github.com/clough42/electronic-leadscrew/blob/master/docs/images/Icons200/WallWart.jpg]] | 5VDC >1A power supply for controller <br> 5.5mm/2.1mm barrel connector center positive | eBay |

# Lathe-Specific Parts
These parts need to be chosen based on the lathe being converted.  The parts listed here are the ones I chose for my Grizzly G0602 benchtop 10x22" lathe.  You may need different components to provide the torque required for your lathe.

| Part | Image | Notes | Sources |
| ---- | :---: | ----- | ------- |
| 5V Quadrature Encoder | [[https://github.com/clough42/electronic-leadscrew/blob/master/docs/images/Icons200/Encoder.jpg]] | Encoder to read the position of the spindle. <br> I used a 1024-pules (4096 count) encoder (Omron E6B2-CWZ6C).<br>Choose an encoder that runs on 5VDC with open-collector outputs. | eBay |
| Servo/Stepper Motor | [[https://github.com/clough42/electronic-leadscrew/blob/master/docs/images/Icons200/ServoMotor.jpg]] | Servo/Stepper motor to drive the leadscrew.<br>I chose a NEMA23 Hybrid Servo<br>Choose a stepper or servo motor with enough torque and<br>speed capability for your lathe.<br>  Steppers run open-loop and cannot detect lost steps.<br>Servos typically have higher speed capability. | eBay |
| Servo/Stepper Driver | [[https://github.com/clough42/electronic-leadscrew/blob/master/docs/images/Icons200/Driver.jpg]] | Driver for your stepper or servo motor.<br>I chose a 3-phase hybrid servo driver that matches my servo.<br>If you use a stepper motor, consider a DSP-based digital driver.| eBay |
| Servo/Stepper Power Supply| [[https://github.com/clough42/electronic-leadscrew/blob/master/docs/images/Icons200/PowerSupply.jpg]] | Power supply for your stepper/servo motor.<br>Choose a supply that provides the voltage and current<br>needed for your motor/driver combo.<br>I used a 48VDC supply for my servo.| eBay |