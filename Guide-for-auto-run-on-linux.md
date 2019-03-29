this guide use "pi" as linux user but user name can be different <br/>
be sure that RS_EOS_Astro be localized in an user space ("/home/pi/...") <br/>
 <br/>
if you are used the installer <a href="https://github.com/jeromefavrou/RS_EOS_Astro/blob/master/INSTALL">INSTALL</a> <br/>RS_EOS_Astro is located in "/home/pi/RS_EOS_Astro/RS_EOS_Astro" <br/> <br/>
we are going to use this file path for guide "/home/pi/RS_EOS_Astro/RS_EOS_Astro" <br/>
1. go to "/etc/init.d" <br/>
 -> `cd /etc/init.d` <br/> <br/>
2. open a text editor on sudo (nano,gedit,...) <br/>
 -> `sudo gedit` <br/> <br/>
3. edit this file as this picture (replace pi by your user name and edit path file if need <br/>
<img src="https://github.com/jeromefavrou/RS_EOS_Astro/blob/master/guide_sh.png"/> <br/> <br/>
4. save as "rs_eos_Astro" in  "/etc/init.d" <br/> <br/>
5. create a symbolic link of this script in the "/etc/rc3.d","/etc/rc3.d","/etc/rc5.d","/etc/rc6.d" <br/>
-> `sudo ln -s /etc/init.d/rs_eos_Astro /etc/rc3.d/S01rs_eos_Astro` <br/>
-> `sudo ln -s /etc/init.d/rs_eos_Astro /etc/rc4.d/S01rs_eos_Astro` <br/>
-> `sudo ln -s /etc/init.d/rs_eos_Astro /etc/rc5.d/S01rs_eos_Astro` <br/>
-> `sudo ln -s /etc/init.d/rs_eos_Astro /etc/rc6.d/K01rs_eos_Astro` <br/> <br/>
6. restart for test that rs_eos_astro run as service  <br/>
-> `shutdown -r -t 0` <br/> <br/>
7. after restart for test you can use a telnet client in localhost (the default port of server is 6789) <br/>
-> `telnet 127.0.0.1 6789` <br/> <br/>