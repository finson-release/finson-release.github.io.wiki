This 'finson-release' account collects packages that I've released to the outside world. It is updated from my development account 'finson' whenever a release milestone occurs.

The first use of this account is to collect the repos associated with the Arduino Luni library for device drivers.

* [FirmataWithDeviceFeature](https://github.com/finson-release/FirmataWithDeviceFeature) A plugin-based version of Firmata. This package is ConfigurableFirmata with the addition of one new capability, DeviceFirmata.  I wrote a pull request to incorporate this into the master branch, but in the meantime this repo will serve.
* [Luni](https://github.com/finson-release/Luni) Implements a framework for device drivers for use on the Arduino.  Also provides a few examples, but since this is the very first official release, I don't have lots of device drivers pre-written yet.
* [LuniJS](https://github.com/finson-release/LuniJS) Javascript interface to Arduino Device Driver library LuniLib via Firmata.
* [LuniTest](https://github.com/finson-release/LuniTest) Standalone tests (Arduino-only, no Firmata, no client) tests/demos of the Luni device driver library.

![Luni DeviceDriver Architecture Drawing](https://cloud.githubusercontent.com/assets/1281452/15873302/e48af75e-2cb2-11e6-97bc-88953287a881.png)