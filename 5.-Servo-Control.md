We implement servo PWM control by adjusting the servo's frequency and duty cycle.

Prior to writing the code, we set the servo's PWM frequency to 50 Hz and the duty cycle to 1, and then measured the servo's angular speed in revolutions/second.


***
**Constant tick:** 

p = GPIO.PWM(12, 1) 

p.ChangeDutyCycle(.1)

Sets the PWM frequency to 1 Hz and the duty cycle to 0.1

The minute hand will tick about once every 35 seconds, rotating approximately 17.5 deg / tick.

***

**Change to international time:**

p = GPIO.PWM(12, 50) # 50 Hz

p.ChangeDutyCycle(1)

Sets the PWM frequency to 50 Hz and the duty cycle to 1

This combination of frequency and duty cycle causes the servo to rotate quickly. The rest of change_time() in "final_code_with_time_adjust.py" then finds the difference between the current time and the goal (the specified international time), and calculates how long the servo should turn based off our servo's revolution/second measurement.

