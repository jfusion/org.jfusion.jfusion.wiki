#Additional Frameless Information
Once you have set up the menu link using the [[Setting Up Menu Links|Jfusion 2.x Visual Integration Menu Links]] document, you may notice the output isn't exactly what you were expecting. The forum or other integrated software may be garbled, distorted and out of place. This occurs because of CSS conflicts between Joomla! and the integrated software.

The best way to resolve CSS conflicts is to use [[FireBug|https://addons.mozilla.org/firefox/addon/1843]], a great tool created for [[FireFox|http://www.getfirefox.com]]. FireBug helps find the CSS conflicts and even lets you test them before you apply it to your Style/Theme/Template files.

You can also rename the CSS tags of one software so that they do not conflict. [[Mehdi's CSS Integrator tool shall help you achieve this|http://www.mehdiplugins.com/misc/cssintegrator.htm]].

JFusion 2.0.0 shall have an inbuilt tool to easily fight CSS conflicts. Our developers are working on the same.

Our developers have written additional documentation for specific software integrations.

  * **[[phpBB|Jfusion 2.x phpBB]]**
  * **[[SMF|Jfusion 2.x SMF]]**
  * **[[vBulletin|Jfusion 2.x vBulletin]]**
  * **[[Magento|Jfusion 2.x Magento]]**
  * **[[Moodle|Jfusion 2.x Moodle]]**
  * **[[DokuWiki|Jfusion 2.x DokuWiki]]**
  * **[[Gallery 2|Jfusion 2.x Gallery 2]]**

**Note** If the software in question encrypts the output with gzip, the encryption must be disabled.
