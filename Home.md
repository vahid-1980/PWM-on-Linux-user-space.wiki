Welcome to the PWM-on-Linux-user-space wiki!
What if you need to have PWM on your Embedded linux system? of course one way is to go to the kernel level, make your driver and facilitate it with the needed files and nodes in user space, compile the kernel (hopefully all goes well), then write an application in user space to use that driver through POSIX system-calls and there you have it. But there is another more convenient way!

PWM could be used to simply dim the light of LED or control a DC-Motor by controlling the average of power received by LED or Motor. Of course there are other things to do with PWM and all is tangible through variable duty-cycle. PWM is a squire wave, so duty-cycle is the ON-time to the Period and its phrase by percentage, e.g. duty-cycle of 50% means half of the period it's ON and other half it's zero.

There are PWM generators almost on all SOCs and if kernel does not use them and the proper config is ON in the kernel (if you are using rpi or beagle bone for example, it is ON already), then under /sys.class/pwm/ you would see number of pwmchips (pwm controllers your SOC has) and under any of them (e.g. /sys/class/pwm/pwmchip0/) you would see: some file and folders which the most important ones are: 'export' , 'unexport' and 'npwm' npwm is a file that if you read it, it will tell you how many pwm outputs are in this pwmchip and by writing the number of the desired output to the export file :

echo 0 > /sys/class/pwm/pwmchip0/export a directory named pwm0 will magically appears there! look under it: ls /sys/class/pwm/pwmchip0/pwm0/ there are three important file here: 'enable', 'period' and 'duty_cycle' write the desired period and duty-cycle you want to those files in nano-second and then write a one to enable file! you would have the pwm. echo 10000000 > /sys/class/pwm/pwmchip0/pwm0/period

echo 4000000 > /sys/class/pwm/pwmchip0/pwm0/duty_cycle

echo 1 > /sys/class/pwm/pwmchip0/pwm0/enable

﻿It will generate a pulse with 10 ms period and 4 ms ON and 6 ms OFF hence 40% duty-cycle. There are other files on that directory which you would find interesting and I leave it to you to play with them :) . the beauty is that, these all could be scripted! no need to code! I should also say that if you what the back-light function there is a subsystem in linux built for this purpose and you don't need to get involve directly wit the PWM subsystem! The same goes on with LED.

Good NEWS! take a look at /sys/class/gpio/ ..... the same thing there for GPIO!

(There are pros and cons to it! so chose the way you develop your driver, wisely!)