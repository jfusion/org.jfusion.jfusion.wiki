<h1 class="sectionedit1"><a name="general" id="general">General</a></h1>

<h2 class="sectionedit2"><a name="description" id="description">Description</a></h2>

<p>
Description of the plugin, can be changed should you have more than one copy.
</p>

</div>

<h2 class="sectionedit3"><a name="full_url_to_software" id="full_url_to_software">Full URL to Software</a></h2>

<p>
Refers to the complete <acronym title="Uniform Resource Locator">URL</acronym> to the software. It should look something like this <a href="/web/20160828134341/http://www.yourdomain.com/software" class="urlextern" title="http://www.yourdomain.com/software" rel="nofollow">http://www.yourdomain.com/software</a>
</p>

</div>

<h2 class="sectionedit4"><a name="full_path_to_software" id="full_path_to_software">Full Path to Software</a></h2>
<div class="level2">

<p>
This refers to the path of the integration installation on your server. It shall look something like this /home/my_account_name/my_domain_name/integration or /var/www/httpdocs/integration depending on your server setup. To help you determine the path you need for this integration jFusion has filled in the path to the Joomla installation.
</p>

</div>

<h2 class="sectionedit5"><a name="login_identifier" id="login_identifier">Login Identifier</a></h2>
<div class="level2">

<p>
The setting comes into play when the Master software does not support usernames but allows the use of only email addresses for authetication and logging in. One such software supported at the moment by JFusion is Magento. In case you happen to use Magento as the Master, set this setting to 'E-mail'. Otherwise leave it as 'Username'.
</p>

</div>

<h1 class="sectionedit6"><a name="database" id="database">Database</a></h1>
<div class="level1">

</div>

<h2 class="sectionedit7"><a name="database_type" id="database_type">Database Type</a></h2>
<div class="level2">

<p>
Database Type (ie mysql)::The type of database. mysql, mysqli etc. are among the various options.
</p>

</div>

<h2 class="sectionedit8"><a name="database_host" id="database_host">Database Host</a></h2>
<div class="level2">

<p>
The database host. Most hosts use 'localhost' to connect to their databases but certain provide specific URLs to access their databases like 'db.yourdomain.com'. Remote MYSQL is possible too. Choose accordingly
</p>

</div>

<h2 class="sectionedit9"><a name="database_name" id="database_name">Database Name</a></h2>
<div class="level2">

<p>
The name of your Database used to install and run the integration
</p>

</div>

<h2 class="sectionedit10"><a name="database_username" id="database_username">Database Username</a></h2>
<div class="level2">

<p>
The username required to access the database
</p>

</div>

<h2 class="sectionedit11"><a name="database_password" id="database_password">Database Password</a></h2>
<div class="level2">

<p>
The password used to access the database for the above mentioned username.”
</p>

</div>

<h2 class="sectionedit12"><a name="table_prefix" id="table_prefix">Table Prefix</a></h2>
<div class="level2">

<p>
The table prefix for Moodle tables in the Database.
</p>

</div>

<h2 class="sectionedit13"><a name="database_charset" id="database_charset">Database Charset</a></h2>
<div class="level2">

<p>
Character set of the database.
</p>

</div>

<h1 class="sectionedit14"><a name="user_options" id="user_options">User Options</a></h1>
<div class="level1">

</div>

<h2 class="sectionedit15"><a name="usergroup_map" id="usergroup_map">Usergroup Map</a></h2>
<div class="level2">

<p>
Usergroup Map, seperate each group by comma ,
</p>

</div>

<h2 class="sectionedit16"><a name="auto_update_activation" id="auto_update_activation">Auto Update Activation</a></h2>
<div class="level2">

<p>
If set to yes and plugin is set as slave, plugin's user's activation status will automatically be updated to that of the masters.
</p>

</div>

<h2 class="sectionedit17"><a name="auto_update_email" id="auto_update_email">Auto Update Email</a></h2>
<div class="level2">

<p>
If set to yes and plugin is set as slave, plugin's user's email will automatically be updated to that of the masters.
</p>

</div>

<h2 class="sectionedit18"><a name="auto_update_bans" id="auto_update_bans">Auto Update Bans</a></h2>
<div class="level2">

<p>
If set to yes and plugin is set as slave, plugin's user's ban status will automatically be updated to that of the masters.
</p>

</div>

<h2 class="sectionedit19"><a name="create_new_user_in_this_software_for_inactive_users" id="create_new_user_in_this_software_for_inactive_users">Create new user in this software for inactive users?</a></h2>
<div class="level2">

<p>
When in slave mode should a new user be created for inactive users in the master?
</p>

</div>

<h2 class="sectionedit20"><a name="create_new_user_in_this_software_for_blocked_users" id="create_new_user_in_this_software_for_blocked_users">Create new user in this software for blocked users?</a></h2>
<div class="level2">

<p>
When in slave mode should a new user be created for blocked users in the master?
</p>

</div>

<h2 class="sectionedit21"><a name="allow_user_deletion" id="allow_user_deletion">Allow user deletion</a></h2>
<div class="level2">

<p>
If set to yes, the user will be deleted from plugin if deleted from Joomla!
</p>

</div>

<h2 class="sectionedit22"><a name="reassign_blogs_and_urls" id="reassign_blogs_and_urls">Reassign blogs and urls</a></h2>
<div class="level2">

<p>
When deleting a user you can choose to either delete all posts and links from that user or reassign them to another user. You can specify if and if yes to which user will own the blogs and urls of deleted users. WARNING, if the user with the specified username does not exist the posts and urls will be deleted!
</p>

</div>

<h1 class="sectionedit23"><a name="curl_-_general" id="curl_-_general">cURL - General</a></h1>
<div class="level1">

</div>

<h2 class="sectionedit24"><a name="type_of_integration" id="type_of_integration">Type of integration</a></h2>
<div class="level2">

<p>
Type 0 makes Curl use one session for reading the loginpage and posting. Type 1 makes Curl use seperate sessions. Type 2: use type 0 for Login and type 1 for Logout. Type 3: use type 1 for Login and type 0 for logout
</p>

</div>

<h2 class="sectionedit25"><a name="http_authentication" id="http_authentication">HTTP Authentication</a></h2>
<div class="level2">

<p>
Enable this if the integrated software's source directory is protected
</p>

</div>

<h2 class="sectionedit26"><a name="http_auth_username" id="http_auth_username">HTTP Auth Username</a></h2>
<div class="level2">

<p>
Username to authenticate for password protected directories. Only applicable if <acronym title="Hyper Text Transfer Protocol">HTTP</acronym> authentication is enabled.
</p>

</div>

<h2 class="sectionedit27"><a name="http_auth_password" id="http_auth_password">HTTP Auth Password</a></h2>
<div class="level2">

<p>
Password to authenticate for password protected directories. Only applicable if <acronym title="Hyper Text Transfer Protocol">HTTP</acronym> authentication is enabled.
</p>

</div>

<h1 class="sectionedit28"><a name="curl_-_cookies" id="curl_-_cookies">cURL - Cookies</a></h1>
<div class="level1">

</div>

<h2 class="sectionedit29"><a name="cookie_domain" id="cookie_domain">Cookie Domain</a></h2>
<div class="level2">

<p>
First try leaving this value empty. In the majority of the installations this will work. If the login checker shows no errors and you are not logged in then it is time to set this cookie domain field. If you do so, it is very essential to set this value also correctly in your Integration administration . The value should be set in both locations to '.yourdomain.com' (Without the ' '). This governs the cookie domain the generated cookies owns and is essential for dual login to work perfectly
</p>

</div>

<h2 class="sectionedit30"><a name="cookie_path" id="cookie_path">Cookie Path</a></h2>
<div class="level2">

<p>
Usually / works fine. However, this item should be set the same as in the integration. If using a path, put a slash at the end, like in /joomla/
</p>

</div>

<h2 class="sectionedit31"><a name="cookie_expiration_time" id="cookie_expiration_time">Cookie Expiration Time</a></h2>
<div class="level2">

<p>
Cookie expiry time (secs).  Set to 0 to set the cookie as a session cookie.
</p>

</div>

<h2 class="sectionedit32"><a name="cookie_on_secure_connection_only" id="cookie_on_secure_connection_only">Cookie on Secure connection only</a></h2>
<div class="level2">

<p>
Cookie on Secure connection only
</p>

</div>

<h2 class="sectionedit33"><a name="cookie_http-only" id="cookie_http-only">Cookie HTTP-only</a></h2>
<div class="level2">

<p>
Should we use a <acronym title="Hyper Text Transfer Protocol">HTTP</acronym>-only cookie? This depends on the settings in Joomla and integration software. If they use <acronym title="Hyper Text Transfer Protocol">HTTP</acronym>-only cookies, this should be set to yes.
</p>

</div>

<h2 class="sectionedit34"><a name="cookies_to_be_overrriden" id="cookies_to_be_overrriden">Cookies to be overrriden</a></h2>
<div class="level2">

<p>
This is a special field that makes it possible to override, eg set a different value for a cookie that the integration software wants to set. Used for a reversed dual login, like Magento en Moodle where you are allowed to login in the integration and in Joomla. Please note that you need special software to enable this, sometimes a core hack. Not part of JFusion Example: login[indirect]=no,redirect=/
</p>

</div>

<h2 class="sectionedit35"><a name="cookies_not_to_be_touched" id="cookies_not_to_be_touched">Cookies not to be touched</a></h2>
<div class="level2">

<p>
When logging out, the routines delete all cookies set by the integration by default. Specify cookies here for something like 'remember me' cookies. You will see a default here when we know about such cookies. The form is COOKIE=0 when a non session cookie must be kept. Seperate cookies with a comma. Exampel: MOODLEID_=0
</p>

</div>

<h1 class="sectionedit36"><a name="curl_-_login" id="curl_-_login">cURL - Login</a></h1>
<div class="level1">

</div>

<h2 class="sectionedit37"><a name="url_to_login_form_page" id="url_to_login_form_page">URL to login form page</a></h2>
<div class="level2">

<p>
This full <acronym title="Uniform Resource Locator">URL</acronym> should point to the page where the login form is displayed
</p>

<h2 class="sectionedit38"><a name="brute_force_login" id="brute_force_login">Brute Force Login</a></h2>
<div class="level2">

<p>
::Normally the login routines will pickup existsig cookies when logging in. With the brute force option these cookies will not be presented to the integration when logging in.
</p>

<h2 class="sectionedit39"><a name="id_of_loginform" id="id_of_loginform">ID of loginform</a></h2>
<div class="level2">

<p>
ID or name of the login form. You can find this by displaying the page source of the login page. Use the action field as an ID when this is a name/id less form
</p>


<h2 class="sectionedit40"><a name="post_to_relative_path" id="post_to_relative_path">Post to relative path</a></h2>
<div class="level2">

<p>
Whether the loginform contains a relative path for the action parameter
</p>

</div>

<h2 class="sectionedit41"><a name="the_id_of_the_login_form_identifier_field" id="the_id_of_the_login_form_identifier_field">The ID of the login form identifier field</a></h2>
<div class="level2">

<p>
The is either the username or the email address, used to identify the user.Only fill in this field when you have a login form with non standard id and name for the username field. The routines will try to find this username field by testing for common names for id or name of the username in the form.
</p>

</div>

<h2 class="sectionedit42"><a name="the_id_of_the_login_form_password_field" id="the_id_of_the_login_form_password_field">The ID of the login form password field</a></h2>
<div class="level2">

<p>
The ID of the login form password field
</p>

</div>

<h2 class="sectionedit43"><a name="include_hidden_post_data" id="include_hidden_post_data">Include hidden post data</a></h2>
<div class="level2">

<p>
Add hidden values during the POST of the form
</p>

</div>

<h2 class="sectionedit44"><a name="include_button_post_data" id="include_button_post_data">Include button post data</a></h2>
<div class="level2">

<p>
Add button values during the POST of the form
</p>

</div>

<h1 class="sectionedit45"><a name="curl_-_logout" id="curl_-_logout">cURL - Logout</a></h1>
<div class="level1">

</div>

<h2 class="sectionedit46"><a name="logout_type" id="logout_type">Logout Type</a></h2>
<div class="level2">

<p>
There are three ways the curl routines can handle logout. Ur: The integration uses a logout link to logout. You may specify field/data pairs to post in this case. Form: The integration uses the modified login form to logout. Here you can set the action parameter being relative or not. Brute Force. Not really a logout. The routins mimic a user closing the browser and ending a session that way. After a set timeout the integration will internally close the session as well
</p>

</div>

<h2 class="sectionedit47"><a name="url_to_log_out" id="url_to_log_out">URL to log out</a></h2>
<div class="level2">

<p>
This full <acronym title="Uniform Resource Locator">URL</acronym> should eitherpoint to the page where the logout form is displayed, or the <acronym title="Uniform Resource Locator">URL</acronym> for a logout link
</p>

</div>

<h2 class="sectionedit48"><a name="post_to_relative_path1" id="post_to_relative_path1">Post to relative path</a></h2>
<div class="level2">

<p>
Whether the loginform contains a relative path for the action parameter
</p>

</div>

<h2 class="sectionedit49"><a name="post_string_for_url_type_logout" id="post_string_for_url_type_logout">Post string for URL type logout</a></h2>
<div class="level2">

<p>
String for variables to post when logging out with type URLlogout (field1=xx&amp;amp;field2=yyy&amp;amp;…)
</p>