#Additional Frameless Information
Once you have set up the menu link using the [[jfusion2.x:visual_integration:setting_up_menu_links|Setting Up Menu Links]] document, you may notice the output isn't exactly what you were expecting. The forum or other integrated software may be garbled, distorted and out of place. This occurs because of CSS conflicts between Joomla! and the integrated software.

The best way to resolve CSS conflicts is to use [[https://addons.mozilla.org/firefox/addon/1843|FireBug]], a great tool created for [[http://www.getfirefox.com|FireFox]]. FireBug helps find the CSS conflicts and even lets you test them before you apply it to your Style/Theme/Template files.

You can also rename the CSS tags of one software so that they do not conflict. [[http://www.mehdiplugins.com/misc/cssintegrator.htm|Mehdi's CSS Integrator tool shall help you achieve this]].

JFusion 2.0.0 shall have an inbuilt tool to easily fight CSS conflicts. Our developers are working on the same.

Our developers have written additional documentation for specific software integrations.

  * **[[jfusion2.x:phpbb:frameless|phpBB]]**
  * **[[jfusion2.x:smf:frameless|SMF]]**
  * **[[jfusion2.x:vbulletin:frameless|vBulletin]]**
  * **[[jfusion2.x:magento:frameless|Magento]]**
  * **[[jfusion2.x:moodle:frameless|Moodle]]**
  * **[[jfusion2.x:dokuwiki:frameless|DokuWiki]]**
  * **[[jfusion2.x:gallery2:frameless|Gallery 2]]**

**Note** If the software in question encrypts the output with gzip, the encryption must be disabled.
