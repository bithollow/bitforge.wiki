#Agenda

## Milestones

### 1. M1
- issue: prepare BH0.2A layout
  - output: layout documents
- issue: prepare BOM and parts
  - output: BOM list file, full parts
- issue: produce BH0.2A evaluate boards
  - output: at least 3 BH0.2A evaluate boards
- issue: verify produced boards
  - output: report
- hardware feature check list:
  - 10dof imu
  - gps
  - pwm rgbled
  - gpio leds
  - expansion connectors: SPI/I2C/UART
  - pwm input/output
  - RTC
  - Analog input
  - EEPROM
  - HAT standard
- issue: update to Copter-3.3
  - output: Stable flying version with all exist sensors working
- issue: BH support ultra sonic sensor
  - output: Support ultra sonic sensor
- issue: update to Linux 4.1.6?
  - output: preempt-rt patched Linux 4.1.6 for RPI armv7a-hf
- issue: Linux wifi driver
  - output: support usb wifi we have
- issue: integrate wifi + avahi daemon + RTC control control to rootfs
  - output: rpi.img.bz2 with all updated software
- software feature check list:
  - APM Copter 3.3
  - SoftAP/Station
  - Preempt-rt Linux 4.1.6

### 2. M2
- issue: merge our changes to ardupilot.git to upstream
  - output: changes accepted and merged to upstream
- issue: create website skeleton
  - output: layout templates could be used for various Markdown pages/posts
- issue: create website Documentation
  - output: wiki pages for users and developers
- issue: create website blog
  - output: blog pages could be updated conveniently
- issue: create website BH specification page
  - output: page lists BH hardware/software specification
- issue: design/implement driver interfaces demonstration
  - MPU6050
  - MPU9250
  - HMC5883L
  - MS5611
  - PCA9685
  - Ublox NEO M8N
  - DS1339
  - ADS1115
  - EEPROM
  - output: source code
- issue: application demonstration
  - IMU
  - LED
  - GPS
  - BARO
  - Brushless motor
  - output: source code
- issue: visual/auditory demonstration for crowd funding
  - what we do, mission/vision/value
  - BH hardware introduction
  - BH software features
  - BH target user
  - output: video/voice/photo
- issue: crowd funding plan
  - output: plan on website
- issue: kickoff crowd funding
  - output: BH on indegogo/kickstart/or others...

### 3. M3
- issue: Tower support Baidu map
  - output: source code
- issue: Tower support Gaode map
  - output: source code
- issue: Tower connected to BH+RPI2
- issue: Tower full function to BH+RPI2
- issue: APM Planner 2 support Baidu map
- issue: APM Planner 2 support Gaode map
- issue: APM Planner 2 support update APM firmware into RPI2