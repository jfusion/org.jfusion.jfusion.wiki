#Requirements

Requirements for JFusion are as follows;
  * Joomla! 3.x+
  * PHP 5.3.1 +
  * MySQL (InnoDB support required) 5.1 +
  * cURL Library for PHP (necessary for some plugins to perform correctly, and jfusion functions)

##Software Integrations That Require cURL
dokuwiki\\
joomla_ext\\
Magento\\
Moodle\\
osCommerce\\
smf\\
smf2\\
vBulletin\\
WordPress\\

#Recommendations
  * PHP memory limit at least 32 megabytes. (This is mainly a problem when running in the frameless mode. Frameless is like running two programs at once. When running without frameless, the default 16 megabytes should be enough.)

#Incompatible Software
The following programs/plugins/etc are __incompatible__ with JFusion. (SH404SEF should work if you enable full URL parsing in the JFusion plugin.)
  * sh404sef (joomla plugin) - __Discuss in Forums__:[[http://www.jfusion.org/index.php/forums/viewtopic.php?f=14&t=3070|here]]         __SH404SEF JFusion plugin__: [[http://code.google.com/p/jfusion/source/browse/trunk/side_projects/sh404sef_plugin/com_jfusion.php|here]].
  * phpbb-SEO (phpbb3 plugin) - works, but not in frameless mode.  
  * VBSEO (vbulletin plugin) - works, but not in frameless mode.  Discuss in the forums [[http://www.jfusion.org/index.php/forums/viewtopic.php?f=41&t=3072 | here]] and Read [[http://www.jfusion.org/index.php/forums/viewtopic.php?p=25235#p25235 | this]].  
  * CSS in your software templates! The frameless mode is great but you often need to "play with the CSS" for either Joomla or your "Plugged in" software. For more information, see [[jfusion2.x:visual_integration:frameless_guide|Additional Frameless Information]].
  * vBulletin without a valid license.
  * vBulletin - the redirect plugin will not work with custom vBulletin admincp and modcp directories. (A fix is planned.)
  * Certain plugins for vBulletin may not work - see the [[http://www.jfusion.org/index.php/docs/doku.php?id=vbulletin;vb_requirements|vBulletin specific documentation]].
  * JoomSuite User's 'Reactivate' plugin - __Source__: [[http://www.jfusion.org/index.php/forums/viewtopic.php?p=19822#p19822|here]]
  * Frameless doesn't display well in IE6. Try jfusion.org itself as an example.
Did you find some software that is not compatible with JFusion? Too shy to add it to the wiki here? Please reply to this thread: [[http://www.jfusion.org/index.php/forums/viewtopic.php?f=14&t=3144|Incompatible software]]
