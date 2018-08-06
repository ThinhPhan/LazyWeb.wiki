# Raspi - Connect RTC DS3231 using I2C

## Preparations

What is the RTC - Real Time Clock module, which keeps time even when the power is off, or the battery removed.

### Hardware

- DS3231 - most precise. 
- ~~DS1307~~ - cheap, common. But useless -> throw to the trash bin. 

## Wiring

## Setup

### Step 1: Setup I2C on Pi

I2C is a very commonly used standard designed to allow one chip to talk to another. So, since the Raspberry Pi can talk I2C we can connect it to a variety of I2C capable chips and modules.

```bash
sudo raspi-config
# Interfacing Options -> Advanced Options -> I2C

sudo reboot
```
OR using `Device Tree Overlay`
```bash
sudo nano /boot/config.txt

# Add this line to support ds3231/ds1307/pcf8523
# at the end of file
dtparam=i2c_arm=on
dtoverlay=i2c-rtc,ds3231

sudo reboot
```

### Step 2: Verify I2C
check the i2c module is running by using the following command :

```bash
lsmod | grep i2c_
lsmod | grep rtc
```

That will list all the modules starting with `i2c_`. If it lists “i2c_bcm2835” then the module is running correctly.

```bash
sudo apt-get install -y python-smbus i2c-tools
```

Testing: 
```bash
sudo i2cdetect -y 1

# Output
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
20: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- 68 -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```
Output: DS3231 is at address `0x68`

> Now that we have the module wired up and verified that you can see the module with i2cdetect, we can set up the module.

### Step 3: Disable Fake Clock

```bash
sudo apt-get -y remove fake-hwclock
sudo update-rc.d -f fake-hwclock remove
sudo systemctl disable fake-hwclock
```
Disable `systemd-timesyncd`:
```bash
timedatectl set-ntp false
```

Start `Real Clock`:

Run `sudo nano /lib/udev/hwclock-set` and **comment out** these three lines:

```bash
#if [ -e /run/systemd/system ] ; then
# exit 0
#fi
```

Outputs the time
`cat /proc/driver/rtc`

## Sync Time from Pi to RTC

```bash
# Read from RTC
sudo hwclock -r

# Get time from the Internet
date

# Write the time to RTC
sudo hwclock -w
```

#### 
## References
- [How to install Real Time Clock (RTC) on Raspbian?](https://raspberrypi.stackexchange.com/a/38304/39762)
- [Adding a DS3231 Real Time Clock To The Raspberry Pi](https://www.raspberrypi-spy.co.uk/2015/05/adding-a-ds3231-real-time-clock-to-the-raspberry-pi/)
- [Adding a Real Time Clock to Raspberry Pi](https://learn.adafruit.com/adding-a-real-time-clock-to-raspberry-pi?view=all)
- [Raspberry Pi: Adding a Real-Time Clock on Raspbian Jessie](https://kd8twg.net/2015/10/29/adding-a-real-time-clock-on-raspbian-jessie/)
