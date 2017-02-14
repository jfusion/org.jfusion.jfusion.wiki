<div class="page">
    
    



<h1 class="sectionedit1"><a name="user_synchronisation" id="user_synchronisation">User Synchronisation</a></h1>
<div class="level1">

<p>
The following is the procedure to perform a user sync between software(s). <strong>Before a sync is performed the plugin should be configured and set as Master or Slave</strong>. 
</p>

<p>
On the Joomla administration menu go to “Components - JFusion - New User Sync”. 
</p>

<p>
The following are the settings that are configurable on the user sync screen;
</p>

<p>
<img src="https://s11.postimg.org/5gld9l8z7/8f5987891a7329966af5fc7f0224f419_media_850x259.png" class="media" alt="" width="850">
</p>

</div>

<h2 class="sectionedit2"><a name="direction_of_sync" id="direction_of_sync">Direction of sync</a></h2>
<div class="level2">

<p>
The first drop down box decides the direction of user sync i.e. <strong>Master to Slave</strong> which implies copying users from Master software to slave software or <strong>Slave to Master</strong> which implies copying users from Slave software to Master.
</p>

</div>

<h2 class="sectionedit3"><a name="plugins_to_be_included" id="plugins_to_be_included">Plugins to be included</a></h2>
<div class="level2">

<p>
The user is free to choose the plugin(s) to be included in the user sync. To include or exclude the plugin choose the appropriate option from the second drop down box.
</p>

</div>

<h2 class="sectionedit4"><a name="normaladvanced_output" id="normaladvanced_output">Normal/Advanced Output</a></h2>
<div class="level2">

<p>
Decides the output of the user sync. As the name suggests the Advanced mode shows relatively more information about the performed user sync than the normal mode.
</p>

</div>

<h2 class="sectionedit5"><a name="user_syncs_with_large_number_of_users" id="user_syncs_with_large_number_of_users">User Syncs with large number of users</a></h2>
<div class="level2">

<p>
Apache timeouts *are* going to be a major problem for large usersyncs.  If your User Syncs fail unexpectedly at the 5 minute mark (ie. 300) seconds read <a href="https://web.archive.org/web/20160827191330/http://www.jfusion.org/index.php/forums/viewtopic.php?p=20399#p20399" class="urlextern" title="http://www.jfusion.org/index.php/forums/viewtopic.php?p=20399#p20399" rel="nofollow">this post</a> for a workaround. 
</p>

</div>

<h2 class="sectionedit6"><a name="user_sync_-_details_and_mechanisms" id="user_sync_-_details_and_mechanisms">User Sync - details and mechanisms</a></h2>
<div class="level2">

<p>
Please read <a href="https://web.archive.org/web/20160827191330/http://www.jfusion.org/index.php/forums/viewtopic.php?f=14&amp;t=4373" class="urlextern" title="http://www.jfusion.org/index.php/forums/viewtopic.php?f=14&amp;t=4373" rel="nofollow">this thread</a> regarding the details of User Syncing. Ie. conflict resolutions, etc.
</p>