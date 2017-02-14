<h2 class="sectionedit1"><a name="here_are_step_by_step_instructions_to_setup_a_website_with_joomla_and_wordpress_integration" id="here_are_step_by_step_instructions_to_setup_a_website_with_joomla_and_wordpress_integration">Here are step by step instructions to setup a website with Joomla and Wordpress integration.</a></h2>
<div class="level2">
<ol>
<li class="level1"><div class="li"> The best option is to install either Joomla or Wordpress in your websites root, depending on the page you want your visitors to see when they access your website. For now we assume you put Joomla in the root of your website.</div>
</li>
<li class="level1"><div class="li"> Now install Joomla following their instructions</div>
</li>
<li class="level1"><div class="li"> Install Wordpress in a subdirectory of your website, lets say &lt;root&gt;/Wordpress. Of course you follow their installation instructions.</div>
</li>
<li class="level1"><div class="li"> Go to <a href="/web/20160827180001/http://www.jfusion.org/index.php/docs/doku.php?id=visual_integration;guide" class="urlextern" title="http://www.jfusion.org/index.php/docs/doku.php?id=visual_integration;guide" rel="nofollow">http://www.jfusion.org/index.php/docs/doku.php?id=visual_integration;guide</a> . Note that the Wordpress plugin will not support frameless integration for versions 1.x of JFusion. For now we are going to use the direct link methode. Joomla can run Wordpress in a wrapper and you can experiment with it, but we are going to get it to work first using the easiest methode to setup.</div>
</li>
<li class="level1"><div class="li"> To handle cookies properly we should add some lines to the Wordpress configuration file wp-config.php. Note that in a simple Joomla-Wordpress setup this is not absolutely needed, but the following configuration changes prepaires multisite operation and is mandatory for setups with more than one JFusion integration. Add the following lines:<pre class="code">  /* changes to be made for operating JFusion properly on MU systems */
  define('COOKIE_DOMAIN', '.yourdomain.com');
  define('ADMIN_COOKIE_PATH', '/');
  define('COOKIEPATH', '/');
  define('SITECOOKIEPATH', '/');
  define( 'COOKIEHASH', 'asdf_arbitrary_string' );
  /*------------------------------------------------------------------*/</pre>
</div>
</li>
<li class="level1"><div class="li"> Go to Joomla admin and install JFusion from <a href="/web/20160827180001/http://www.jfusion.org/" class="urlextern" title="http://www.jfusion.org" rel="nofollow">www.jfusion.org</a>  , following the documentation step 1, 2 and 3 from the documentation at <a href="/web/20160827180001/http://www.jfusion.org/index.php/docs" class="urlextern" title="http://www.jfusion.org/index.php/docs" rel="nofollow">http://www.jfusion.org/index.php/docs</a></div>
</li>
<li class="level1"><div class="li"> Now configure the plugin. Read the next section in these docs for more information on this. Please use the wizard the first time you setup the Wordpress plugin.</div>
</li>
<li class="level1"><div class="li"> Note: Setting up the cookie domain and path is the tricky stuff, for our simple setup you should leave them empty, if you have added the above lines to the configuration file then use the cookie domain and path you used there. The plugin wizard is smart enough to present you with the proper defaults. Do not chnage then yet.</div>
</li>
<li class="level1"><div class="li"> Remember you have to save the plugins setup first and start editing it again to be able to set the usergroup parameters. This is because JFusion knows how to access eFronts database only after the first save.</div>
</li>
<li class="level1"><div class="li"> set Joomla as Master and Wordpress as Slave.</div>
</li>
<li class="level1"><div class="li"> By now jFusion starts complaining about Wordpress needing to have userregistration disabled because it's a slave. This will stop once we made it a master. If you want to leave Wordpress the slave, just disable user registration in Wordpress and JFusion will stop complaining. Ignore the warning at this stage.</div>
</li>
<li class="level1"><div class="li"> USE SIMPLE USERGROUP SYNC! We can go into the advanced mode later. Keeps things simple to get it working.</div>
</li>
<li class="level1"><div class="li"> DO NOT PERFORM THE USERSYNC!</div>
</li>
<li class="level1"><div class="li"> At the end you may choose to have Wordpress as Master and Joomla as slave, BUT FIRST SET JOOMLA AS MASTER AND EFRONT AS SLAVE! We need this to keep the tests simple and prevent us from Joomla's admin being locked out.</div>
</li>
<li class="level1"><div class="li"> OK, so far so good. Now do the final checks.</div>
</li>
<li class="level1"><div class="li"> First the loginchecker. Create a new user in Joomla using Joomla's admin panel. Now use this new users credentials with the loginchecker..If the Loginchecker shows all is OK, create another tab in your browser and open the Wordpress homepage. You should be logged into Wordpress. If you use an already existing tab, refresh the page to see that you are logged in.</div>
</li>
<li class="level1"><div class="li"> Test the logout routine in the same way.</div>
</li>
<li class="level1"><div class="li"> If all is correct, Enable  JFusion (follow the doc)</div>
</li>
<li class="level1"><div class="li"> Now, again, create a new Joomla user using Joomla's admin panel. You should get a message that the user is created in Wordpress as well. Great isn't it?. To be absolutely sure go to Wordpresss admin to see if the new user is really there.</div>
</li>
<li class="level1"><div class="li"> Go to Joomla's admin panel and delete the user you just tested. If you have user deletion enabled in the Wordpress plugin settings, the user should now being deleted in Wordpress as well.</div>
</li>
<li class="level1"><div class="li"> Now go to Joomla's frontend and login using a valid Joomla user. Test if you are logged in. OK? Test logout.</div>
</li>
<li class="level1"><div class="li"> Correct? Make Joomla slave and Wordpresss Master and repeat the previous step</div>
</li>
<li class="level1"><div class="li"> All OK? Congratulations you have successfully setup Jfusion with a Wordpress integration.</div>
</li>
<li class="level1"><div class="li"> You may want to enable JFusions login module. The Wordpress plugin supports this.</div>
</li>
<li class="level1"><div class="li"> For more documentation see our Wiki.</div>
</li>
</ol>
