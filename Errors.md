## OSError: [Errno 121] Remote I/O error

    ``root@f404f901d963:~/catkin_ws# rosrun coffebot motion_body_controller.py`

    `DEBUG:Adafruit_I2C.Device.Bus.1.Address.0X40:Wrote 0x00 to register 0xFA`
    `DEBUG:Adafruit_I2C.Device.Bus.1.Address.0X40:Wrote 0x00 to register 0xFB`
    `DEBUG:Adafruit_I2C.Device.Bus.1.Address.0X40:Wrote 0x00 to register 0xFC`
    `DEBUG:Adafruit_I2C.Device.Bus.1.Address.0X40:Wrote 0x00 to register 0xFD`
    `DEBUG:Adafruit_I2C.Device.Bus.1.Address.0X40:Wrote 0x04 to register 0x01`
    `DEBUG:Adafruit_I2C.Device.Bus.1.Address.0X40:Wrote 0x01 to register 0x00`
    `DEBUG:Adafruit_I2C.Device.Bus.1.Address.0X40:Read 0x01 from register 0x00`
    `DEBUG:Adafruit_I2C.Device.Bus.1.Address.0X40:Wrote 0x01 to register 0x00`
    `Traceback (most recent call last):`
      `File "/root/catkin_ws/src/coffebot/scripts/motion_body_controller.py", line 14, in <module>`
        `body = Body(_d_SERVO_ADDRESS=3, _emotion='neutral')`
      `File "/root/catkin_ws/src/coffebot/src/coffebot/motion/body/body_controller.py", line 22, in __init__`
        `self.d_servo = Servo(address =_d_SERVO_ADDRESS)`
      `File "/root/catkin_ws/src/coffebot/src/coffebot/motion/servo/servo_pca9685.py", line 77, in __init__`
        `self.pca9685 = Adafruit_PCA9685.PCA9685(address)`
      `File "/usr/local/lib/python3.5/dist-packages/Adafruit_PCA9685/PCA9685.py", line 75, in __init__`
        `self.set_all_pwm(0, 0)`
      `File "/usr/local/lib/python3.5/dist-packages/Adafruit_PCA9685/PCA9685.py", line 111, in set_all_pwm`
        `self._device.write8(ALL_LED_ON_L, on & 0xFF)`
      `File "/usr/local/lib/python3.5/dist-packages/Adafruit_GPIO/I2C.py", line 114, in write8`
        `self._bus.write_byte_data(self._address, register, value)`
      `File "/usr/local/lib/python3.5/dist-packages/Adafruit_PureIO/smbus.py", line 236, in write_byte_data`
        `self._device.write(data)`
`OSError: [Errno 121] Remote I/O error``

Likely causes: 
1. there is no device present on that given i2c address
