## Plugin installation

First thing we're going to do is install the plugin.

1. Download the [latest master version](https://github.com/r-a-y/bp-reply-by-email/archive/master.zip) or [tagged version](https://github.com/r-a-y/bp-reply-by-email/releases) of the plugin.
2. Activate and install the plugin.
3. In the WP admin dashboard, navigate to `BuddyPress > BP Reply By Email`

## Which mode should I choose?

When you arrive on the admin page, you'll be able to choose the mode that the plugin should run in.

There are two modes: **Inbound Email** and **IMAP**.

For the majority of sites, you should use **Inbound Email** as the server requirements are not as complicated as IMAP mode and is more reliable.

### (1) Inbound Email Mode

Inbound mode requires using a third-party provider to process emails.  Once the email is processed, the email response is sent back to the WP site for further processing and posting.

The main thing you'll have to do is set up and configure a new subdomain for use with the inbound provider from your domain registrar.

Currently, the following are supported as inbound providers:

* [Postmark](https://postmarkapp.com/) - [Read the wiki guide](https://github.com/r-a-y/bp-reply-by-email/wiki/Postmark) for set up instructions.
* [SendGrid](https://sendgrid.com/) - [Read the wiki guide](https://github.com/r-a-y/bp-reply-by-email/wiki/SendGrid) for set up instructions.
* [SparkPost](https://www.sparkpost.com/) - [Read the wiki guide](https://github.com/r-a-y/bp-reply-by-email/wiki/SparkPost) for set up instructions.
* [Mandrill](http://mandrill.com) - [Read the wiki guide](https://github.com/r-a-y/bp-reply-by-email/wiki/Mandrill) for set up instructions.

Sites hosted on shared hosts should _definitely_ use this option.

As of 2025, Postmark offers a free tier to test inbound email, while SendGrid has a 60-day free trial. SparkPost (now part of Bird) requires being on the Premier tier. Mandrill hasn't been tested since they were acquired by Intuit Mailchimp and might require an update to work correctly, but apparently does offer a demo as well.

To find out the differences between these providers and also a list of potential inbound providers that could be implemented. [View this page](https://github.com/r-a-y/bp-reply-by-email/issues/77).

### (2) IMAP Mode

IMAP mode requires checking an IMAP inbox for a configured duration.  Once the duration is over, the inbox check needs to be triggered again from someone visiting your site.

IMAP mode requires the following server requirements:
* [PHP IMAP module] (http://www.php.net/manual/en/imap.installation.php) (required) (with OpenSSL recommended)
* Safe mode off (recommended)
* A VPS or dedicated server (recommended)

Sites hosted on shared hosts should _not_ use this option.

Technically, this plugin uses the `set_time_limit()` function, which shared hosts mostly ignore.  If you encounter issues, try setting the `Keep Alive Connection` limit in the settings area to a shorter duration like 1 or 2 minutes.  However, this still might not solve the problem.  The codebase could be improved to help those on shared hosts, but this is not a priority at the moment.

v1.0-RC5 implements a better IMAP auto-connect mode.  For more info and how to configure this setting, please view [this page](https://github.com/r-a-y/bp-reply-by-email/wiki/IMAP-Autoconnect-Mode).

To find out how to use GMail and IMAP mode, read this guide:<br>
https://github.com/r-a-y/bp-reply-by-email/wiki/Quick-Setup-with-GMail