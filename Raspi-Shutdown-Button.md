# Raspi - How to Shutdown Properly

Edit this file
`/boot/config.txt`

In short:
`dtoverlay=gpio-shutdown`

Full Options:
`dtoverlay=gpio-shutdown,gpio_pin=3,active_low=1,gpio_pull=up`

## Related Topics:
- [Raspi - Power Off](https://github.com/ThinhPhan/LazyWeb/wiki/Raspi-Power-Off)

## References

Original Post: [Raspberry pi power-down and powerup button](https://www.stderr.nl/Blog/Hardware/RaspberryPi/PowerButton.html)

[Making Your Own RPi Power Button - DZone IoT](https://dzone.com/articles/making-your-own-rpi-power-button)

Another Options:

- [GitHub - fivdi/gpio-button: Hardware momentary push-buttons the Linux way](https://github.com/fivdi/gpio-button)