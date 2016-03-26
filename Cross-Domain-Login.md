#Introduction
Cross Domain configuration is required for logging in to different domain's. This do not work out of the box and it required manual work to setup. This feature is in JFusion 1.8 and higher.

Not ALL plugins have support for this. (all jfusion plugins do, 3rd part plugins might not, as the cookies have to be set via jfusion functions)

#Plugin Configuration

Assuming that we want to login to say SMF on a different domain (site2.com), the Way we tell the jfusion famework that we are going to use the cross domain framework. it is fairly simple. See list below with exambles

Cookie domain
  * **http://site2.com** (this would make the cookies with the cookie domain "site2.com")
  * **https://site2.com** (same as **http://site2.com** but using SSL)
  * **http://.site2.com** (this would make the cookies with the cookie domain ".site2.com")
  * **https://.site2.com** (same as **http://.site2.com** but using SSL)

Note the %%http://%% or %%https://%% in front of the cookie domain normaly it would not be there, it is the http.. that tell jfusion to use cross domain login or not.

#Api Configuration
The api file can be found in components/com_jfusion/jfusionapi.php

If we have set the cookie domain to "**http://.site2.com**" , this tells jfusion the api file is located in **http://site2.com/jfusionapi.php**

Copy the API file to this location, and open the file in your favorite editor.

At the top of the file you will find:

    $secretkey = 'secret passphrase';
    
You need to change this to the secret value located in the joomla_int plugin configuration. (make sure you save the joomla_int configuration or it will generate a new value every time you view the page). if the value is As46Ash753 then it should look like this

    $secretkey = 'As46Ash753';

Thats it, it should then be able to Connect, Note that it requires Curl to use this API!