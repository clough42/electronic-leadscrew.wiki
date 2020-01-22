Having trouble with your Electronic Leadscrew?  Here are some common problems and how to fix them.

## Common Issues

### My hybrid stepper motor doesn't turn

Make sure you're using the extension cable that came with the motor.

The hybrid stepper motor and driver from Automation Technologies comes with an extension cable for the motor encoder.  This is not a straight-through-wired cable; it is an adapter from the pinout of the motor encoder to the pinout expected by the driver.  If you plug the encoder directly into the driver, it will not work. The motor may click.  It might take one step and stop.  The driver may trip and flash an error code.  The solution is to use the extension cable or make your own with the same pinout.

### My leadscrew isn't turning at the right ratio or my threads are the wrong pitch

Have you correctly set ENCODER_RESOLUTION in Configuration.h?  This needs to be set to the number of counts your encoder will produce for one spindle revolution.  Since you are using a quadrature encoder, this is four times the pulse count.  A 1000P/R encoder produces 4000 pulses per revolution.  This setting also needs to account for any gearing between the spindle and the encoder.  If the same 1000P/R encoder is geared 2:1 to the spindle, you would set ENCODER_RESOLUTION to 2000 instead.

If the RPM display on your control panel is correct, you probably have the ENCODER_RESOLUTION set correctly.

Have you correctly set STEPPER_RESOLUTION and STEPPER_MICROSTEPS in Configuration.h?  These should correspond to the stepper or servo motor you are using, plus any gearing or microstepping in your setup.  Stepper motors are typically 200 steps per revolution and a microstep setting of 8:1 (1600 steps/rev) is common.  For this case, values of 200 and 8 would be used.

For a servo motor with a 1000-step encoder connected directly to the leadscrew, you would set STEPPER_RESOLUTION to 1000 and STEPPER_MICROSTEPS to 1.  The same servo connected through a 3:1 gear reduction could be configured with STEPPER_RESOLUTION of 1000 and STEPPER_MICROSTEPS of 3.

If you have both the encoder and stepper configured correctly, check to see if there is any additional gearing between the servo or stepper and the leadscrew.  The G0602 and similar lathes have two knobs on the built-in gearbox.  Mark the leadscrew and the input pulley with a marker and rotate by hand to be sure you have this set at 1:1.  If your lathe has both a leadscrew for threading and separate gears for feeding, make sure you have it set in threading mode.
