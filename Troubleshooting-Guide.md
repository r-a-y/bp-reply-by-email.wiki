### The RBE admin settings screen shows a red "NOT CONNECTED" label, why? <a name="not-connected"></a>

> **Note:** This assumes that you've already entered in the correct credentials for your email address and IMAP settings and have resolved any missing server dependencies you may have.  Read the [quick setup guide](https://github.com/r-a-y/bp-reply-by-email/wiki/Quick-Setup-with-GMail) for more info.

Due to the way RBE works with WordPress' scheduling functions, sometimes you'll need to refresh the page to trigger an inbox check.

Try refreshing the page or navigating to another page.  Then, navigate back to the settings page to see if the green "**CONNECTED**" text shows up.

If you see green, that means RBE is connected to your inbox and will continue to run until the "Keep Alive Connection" limit!

If you still see red, try downloading and installing the [Cron View](http://wordpress.org/extend/plugins/cron-view/) plugin.  Navigate to "**Tools > What's in Cron?**".  This will show all of WordPress' scheduled tasks.  If you find that tasks under the "*Next Due*" column were supposed to fire, but didn't.  Try navigating to your homepage a few times in an attempt to trigger WordPress' cron.  If you still find that your WordPress tasks have not run, then there's a probable issue with WordPress cron on your server, please try posting on the [WordPress support forums](http://wordpress.org/support) for further help.

***

If you have password-protected your site with .htpasswd, you'll have to **whitelist** wp-cron.php from being blocked.

Jay has written a post detailing how you can do that by modifying your .htaccess file [here](http://www.summet.com/blog/2012/04/26/missed-schedule-for-wordpress-posts-due-to-htaccess-password-protection-blocking-wp-cron-php/).  An alternative method is to hook into the '*http_request_args*' filter; the Xili Group outlines how to do that [here](http://dev.xiligroup.com/?p=2260).

Now try to trigger WordPress' scheduled tasks by navigating to your homepage.

### I replied to a RBE email, but it hasn't posted on my site yet <a name="no-post"></a>

As [detailed in the FAQ](https://github.com/r-a-y/bp-reply-by-email/wiki/Frequently-Asked-Questions#wiki-traffic), RBE relies on traffic to your site to trigger the inbox check due to the way WordPress handles its scheduled tasks.

Try reading the section above to see if you're connected to your inbox.

If you've connected successfully, but still haven't seen your post, RBE comes equipped with a debug log.

You can view this log by navigating to **/wp-content/bp-rbe-debug.log** on your server.

Note down any errors you find and either [post a new issue](https://github.com/r-a-y/bp-reply-by-email/issues) publicly or contact me privately [here](http://scr.im/emailray).