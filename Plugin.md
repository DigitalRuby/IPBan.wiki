## IPBan Plugin and Integration
If you have custom software that you want to log failed or successful logins with, you can use https://github.com/DigitalRuby/IPBan/blob/master/IPBanPlugin.cs. This plugin makes it easy to write a failed or successful login with custom software. For example, https://github.com/DigitalRuby/MailDemon uses the plugin to log failed and successful `SMTP` and `HTTPS` attempts that IPBan can then pickup and deal with.

Simply call `IPBanLoginFailed` or `IPBanLoginSucceeded` from your application.

For other programming languages besides C#, the plugin is super lightweight and should be easy to port, just use the same file name and line format for writing to the log file and you should be good to go.

Most existing software probably has an option to write to a log file, so you should setup that option if possible before writing your own custom logging with the plugin.