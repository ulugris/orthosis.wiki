The system uses a [BeagleBone Black SBC](https://beagleboard.org/black) for controlling the orthoses. Everything is powered from a 6S LiPo battery, so a 5V switching voltage regulator is required in order to provide power to the BeagleBone.

Wireless remote control of the system is obtained by attaching a WiFi USB dongle to the BeagleBone. Among the many compatible models existing in the market, in this project we chose the [Edimax EW-7811Un](http://www.edimax.com/edimax/merchandise/merchandise_detail/data/edimax/in/wireless_adapters_n150/ew-7811un/), which is widely available, and is reported to be fully compatible with the BeagleBone.

Each knee is actuated by a [70W Maxon EC-45 flat motor](http://www.maxonmotor.com/maxon/view/product/motor/ecmotor/ecflat/ecflat45/397172) equipped with a [MILE  encoder](http://www.maxonmotor.com/maxon/view/product/sensor/encoder/Encoder-Mile-256-4096imp/462004), and mounted on a 1:160 Harmonic Drive gearbox.

The regulation of the motors is carried out by a pair of [EPOS2 controllers](http://www.maxonmotor.com/maxon/view/product/control/Positionierung/367676). The right motor unit (node 1) is directly connected to the BeagleBone using a mini-USB cable, whereas the left motor one (node 2) is connected to node 1 through the CanOPEN-USB gateway. Since the BeagleBone has only one USB port, and it must be shared with the WiFi adapter, a [compact 4-port hub](http://www.trust.com/en/product/14591-vecco-4-port-usb-2-0-mini-hub-black) is necessary.

Each calf has attached a [SparkFun 9-DOF Razor IMU](https://www.sparkfun.com/products/10736), running a [firmware](https://github.com/ulugris/razor-madgwick-ahrs) specifically developed for this project. The IMUs are hooked up to the BeagleBone using the onboard UARTs 2 and 4, connecting the pins as follows:

  * UART2 Tx: `P9_21` (connect to right IMU Rx)
  * UART2 Rx: `P9_22` (connect to right IMU Tx)
  * UART4 Tx: `P9_13` (connect to left IMU Rx)
  * UART4 Rx: `P9_11` (connect to left IMU Tx)

Additionally, both IMUs need a ground reference (`P9_01` or `P9_02`) and a 3.3V source (`P9_03` or `P9_04`).