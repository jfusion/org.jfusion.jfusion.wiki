#General

##Description
Description of the plugin, can be changed should you have more than one copy.
    
##Full URL to your Joomla Website
Refers to the complete URL to the software. It should look something like this http://www.yourdomain.com/software


#Login
##Login Identifier
The setting comes into play when the Master software does not support usernames but allows the use of only email addresses for authetication and logging in. One such software supported at the moment by JFusion is Magento. In case you happen to use Magento as the Master, set this setting to 'E-mail'. Otherwise leave it as 'Username'.

##Make usernames case insensitive for Joomla logins
Chose if usernames should will be case insensitive


#User
##Username Filter
Perform username filtering based on the following JFusion plugin. This allows you to make usernames case insensitive with the phpBB3 options for instance. If you want the standard Joomla username filtering leave this setting to joomla_int.

##Auto Register Users
You want users authenticated by non-jfusion auth plugins to be automatically created. Leave this option to no, unless you are for instance using a gmail authentication plugin.

##Auto Update Activation
If set to yes and plugin is set as slave, plugin's user's activation status will automatically be updated to that of the masters.

##Auto Update Email
If set to yes and plugin is set as slave, plugin's user's email will automatically be updated to that of the masters.

##Auto Update Bans
If set to yes and plugin is set as slave, plugin's user's ban status will automatically be updated to that of the masters.

##Create new user in this software for inactive users?
When in slave mode should a new user be created for inactive users in the master?

##Create new user in this software for blocked users?
When in slave mode should a new user be created for blocked users in the master?


#Connection
##Allow Connections
Do you want to enable external software to communicate with JFusion?


##Secret
What is the secret key that external software will use to connect to JFusion


#Login & Logout Redirection

##Allow external redirection after login
JFusion and the standard Joomla login modules provides settings for redirection after login ans logout. However they can onlt redirect to a Joomla page. This JFusion option allows to redirect to external sites after login and/or logout.


##Allow external redirection after logout
JFusion and the standard Joomla login modules provides settings for redirection after login ans logout. However they can onlt redirect to a Joomla page. This JFusion option allows to redirect to external sites after login and/or logout.

##After login URL
JFusion and the standard Joomla login modules provides settings for redirection after login ans logout. However they can onlt redirect to a Joomla page. This JFusion option allows to redirect to external sites after login and/or logout.

##After Logout URL
JFusion and the standard Joomla login modules provides settings for redirection after login ans logout. However they can onlt redirect to a Joomla page. This JFusion option allows to redirect to external sites after login and/or logout.
