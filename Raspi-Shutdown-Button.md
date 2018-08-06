# Raspi - How to Shutdown Properly By Press a Button

## Understanding the Shutdown Built-In
Raspi is designed to shut down and wake up by `shorting pins 5 and 6` (`GPIO3 and GND`).

## Setup
Edit this file
`/boot/config.txt`

In short    : `dtoverlay=gpio-shutdown`
Full Options: `dtoverlay=gpio-shutdown,gpio_pin=3,active_low=1,gpio_pull=up`

## Related Topics:
- [Raspi - Power Off](https://github.com/ThinhPhan/LazyWeb/wiki/Raspi-Power-Off)

## References

- [Raspberry pi power-down and powerup button](https://www.stderr.nl/Blog/Hardware/RaspberryPi/PowerButton.html)
- [Making Your Own RPi Power Button - DZone IoT](https://dzone.com/articles/making-your-own-rpi-power-button)
- [How to add a power button to your Raspberry Pi](https://howchoo.com/g/mwnlytk3zmm/how-to-add-a-power-button-to-your-raspberry-pi)

Another option:

- [GitHub - fivdi/gpio-button: Hardware momentary push-buttons the Linux way](https://github.com/fivdi/gpio-button)