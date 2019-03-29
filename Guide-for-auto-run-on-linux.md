this guide use "pi" as linux user but user can be different
be sure that RS_EOS_Astro be localized in an user space ("/home/pi/...")

if you are used the installer <a href="https://github.com/jeromefavrou/RS_EOS_Astro/blob/master/INSTALL">INSTALL</a> RS_EOS_Astro is located in "/home/pi/RS_EOS_Astro/RS_EOS_Astro"

we are going to use this file path for guide "/home/pi/RS_EOS_Astro/RS_EOS_Astro"
1- go to "/etc/init.d"
 -> `cd /etc/init.d`

2- open a text editor on sudo (nano,gedit,...)
 -> `sudo gedit`

3- edit this file as this picture
<img src=""/>

4- save as "rs_eos_Astro" in  "/etc/init.d"

5- create a dynamic link of this scritp in the "/etc/rc3.d","/etc/rc43.d","/etc/rc5.d","/etc/rc6.d"
-> `sudo ln -s /etc/init.d/rs_eos_Astro /etc/rc3.d/S01rs_eos_Astro`
-> `sudo ln -s /etc/init.d/rs_eos_Astro /etc/rc4.d/S01rs_eos_Astro`
-> `sudo ln -s /etc/init.d/rs_eos_Astro /etc/rc5.d/S01rs_eos_Astro`
-> `sudo ln -s /etc/init.d/rs_eos_Astro /etc/rc6.d/K01rs_eos_Astro`

6- restart for test that rs_eos_astro run as service 
-> `shutdown -r -t 0`
7- after restart for test you can use a telnet client in localhost (the default port of server is 6789)
-> `telnet 127.0.0.1 6789`