### 1. 개발환경 구축

`$ sudo apt-get install git curl build-essential`

`$ sudo apt-get install gcc-avr avr-libc binutils-avr avrdude gdb-avr`

***

### 2. github 예제 소스 코드 다운로드

`$ git config --global user.name "Your Name"`

`$ git config --global user.email "Your e-mail"`

`$ git clone https://github.com/funfunyoo/DK-AVR_RTOS.git`

***

### 3. 예제 소스 코드 Build & ISP Programming

> 반드시 경로(path)를 확인할 것! 예) /home/your_id/DK-AVR_RTOS

> 반드시 USB ISP 케이블 디바이스 파일을 확인할 것! 예) $ dmesg | tail | grep ttyUSB

* Fuse bits Setting

`$ sudo avrdude -c avrisp2 -p m32u4 -P /dev/ttyUSB0 -t`

`avrdude> erase`

`avrdude> write efuse 0 0xcb`

`avrdude> write hfuse 0 0xd8`

`avrdude> write lfuse 0 0xff`


* Source Build & ISP programming 

`$ make clean ; make`

`$ make upload`

***

### 4. minicom 설치 및 설정

* minicom 설정 

![minicom-1](https://github.com/funfunyoo/DK-AVR_RTOS/blob/master/minicom/minicom-1.png)

![minicom-2](https://github.com/funfunyoo/DK-AVR_RTOS/blob/master/minicom/minicom-2.png)

![minicom-3](https://github.com/funfunyoo/DK-AVR_RTOS/blob/master/minicom/minicom-3.png)

![minicom-4](https://github.com/funfunyoo/DK-AVR_RTOS/blob/master/minicom/minicom-4.png)


