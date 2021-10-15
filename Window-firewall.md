# Easy way:
(starting from V0.78)

Just run "add_firewall_exception.bat" in administrator mode

# Manual way:

Add a firewall exception: 

Settings -> window firawall 

![](http://puu.sh/n1Qu3/7efb4cbede.png)

-> Advanced settings

![](http://puu.sh/n1QlQ/9cae005a23.png)

Right click on Incoming rule -> new rule

![](http://puu.sh/n1Qng/04082d3160.png)

![](http://puu.sh/n1Qoe/e534031af8.png)

Notice, that you should specify full path to ShinraMeter.exe, without macros like %USERPROFILE%, since it can not be evaluated from system account, which is running firewall.

![](http://puu.sh/n1Qpw/61e1ea9d7d.png)

![](http://puu.sh/n1Qq9/f5219359b3.png)

![](http://puu.sh/n1Qqt/a587cd318c.png)