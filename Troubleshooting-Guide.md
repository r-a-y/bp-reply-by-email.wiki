### I replied to a RBE email, but it hasn't posted on my site yet <a name="no-post"></a>

Here are some things to try:

**(1) Does your site generate enough traffic?**

[Read this FAQ](
https://github.com/r-a-y/bp-reply-by-email/wiki/Frequently-Asked-Questions#why-does-reply-by-email-rely-on-traffic-on-my-site-) for more info.

**(2) Did GMail mark your reply as spam?**

If you're using GMail, see if GMail marked your reply email as spam.  Login to GMail with the credentials you use in RBE and check the "Spam" folder.

If your reply email is in there, then that's the reason your reply was not posted onto the site.

**(3) Are you on a shared host?**

If you're on a shared host, you will not have the most optimal performance.

Read the [Server Requirements](https://github.com/r-a-y/bp-reply-by-email/wiki/Quick-Setup-with-GMail#server-requirements-) section for more info and tips on setting the "Keep Alive Connection" limit to a lower limit like 1 or 2 minutes.

Then, check the RBE debug log.  Read point (4) for more info on this.

**(4) Check the debug log**

If you've connected successfully, but still haven't seen your post, RBE comes equipped with a debug log.

You can view this log by navigating to **/wp-content/bp-rbe-debug.log** on your server.

If you are seeing a lot of "Uh-oh! Looks like RBE is stuck!" entries, then you'll need to set your "Keep Alive Connection" limit to a lower interval until you no longer see this error on a consistent basis.

Note down any errors you find and either [post a new issue](https://github.com/r-a-y/bp-reply-by-email/issues) publicly or contact me privately [here](http://scr.im/emailray).

### bbPress

For bbPress-related issues, view this page:
https://github.com/r-a-y/bp-reply-by-email/wiki/bbPress