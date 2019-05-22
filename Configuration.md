The IPBan config file uses XML. Regular expressions are used extensively. Please read up on regex at https://www.regular-expressions.info/tutorial.html if you are unfamiliar with them. A complete overview of the configuration file follows. This file is DigitalRuby.IPBan.dll.config.

Here are the possible sections that can be defined in the configuration:

- `LogFilesToParse`. This section defines log files to scan periodically. This element must contain a single root element called `LogFiles`. Inside of the `LogFiles` element you can define 0 or more `LogFile` elements. The `LogFile` element is configured as follows:
    - `Source` - a short identifier for the protocol or system being checked for failed logins, i.e. RDP or SSH.
    - `PathAndMask` - add folder and file masks to scan, one entry per line, i.e. `/var/log/auth*.log`.
    - `Recursive` - whether the log file path and mask should scan down through all sub-folders. Can be true or false.
    - `FailedLoginRegex` - a regular expression to scan for failed login text. This regex must have an `ipaddress` group, and ideally a `username` group. Example: `failed\s+password\s+for\s+(invalid\s+user\s+)?(?<username>.+?\s+)from\s+(?<ipaddress>.+?)\s+port\s+[0-9]+\s+ssh`.
    - `SuccessfulLoginRegex` - a regular expression to scan for successful logins. This regex also must have an `ipaddress` group, and ideally a `username` group. for IPBan Pro, this can be used to notify of successful logins, allowing you to take immediate action in the event you see something you don't recognize.
    - `PlatformRegex` - a regular expression to determine what platforms to run this log file on. For example, you don't want to try and scan `/var/log` on Windows. Valid values for this regex are 'Windows' or 'Linux'.
    - PingInterval - how often, in milliseconds, to ping the log file for changes. IPBan forces the log file to flush in order to get the most up-to-date data so this should not be too low. A good default value of 10000 (10 seconds) is good.
    - MaxFileSize - the max file size, in bytes, to allow any scanned file to grow to. Once a scanned file grows beyond this, it will be truncated back to 0 size. Set this to 0 for unlimited size and to disable this truncation.
- IPBan Plugin and Integration
    - If you have custom software that you want to log failed or successful logins with, you can use https://github.com/DigitalRuby/IPBan/blob/master/IPBanPlugin.cs. This plugin makes it easy to write a failed or successful login with custom software. For example, https://github.com/DigitalRuby/MailDemon uses the plugin to log failed and successful `SMTP` and `HTTPS` attempts that IPBan can then pickup and deal with.
    - Simply call `IPBanLoginFailed` or `IPBanLoginSucceeded` from your application.
    - Most existing software probably has an option to write to a log file, so you should setup that option if possible before writing your own custom logging with the plugin.

- `ExpressionsToBlock` - on Windows, this element contains the event viewer expressions to check for failed logins. This element must have a single `Groups` element, which can contain 0 o more `Group` elements. The `Group` element is configured as follows:
    - `Source` - a short identifier for the protocol or system being checked for failed logins, i.e. RDP or SSH.
    - `Keywords` - the event viewer keywords to check, this uses a boolean `AND` to match, example: 0x8010000000000000.
    - `Path` - the event viewer path to check, i.e. `Application` or `Security`.
    - `Expressions` - contains 1 or more Expression elements. The Expression element contains `XPath` and `Regex` elements. Both must match in order for the event log entry to be considered. `Regex` can be left blank to simply check for the existence of the element in the event log entry. Example: `<Expression><XPath>//EventID</XPath><Regex>^(4625|5152)$</Regex></Expression>`
    - At least one of the `Expression` elements must have a `Regex` element with an `ipaddress` group, and ideally a `username` group as well.
- `ExpressionsToNotify` - on Windows, this element contains the event viewer expressions to check for successful logins. This element is setup and configured identically to the `ExpressionsToBlock` element, except that it is looking for successful logins instead of failed logins. For IPBan Pro, these successful logins can send notifications so you take immediate action if you see something you don't recognize.
- `appSettings` - this section contains settings that control how IPBan operates, how long to ban ip addresses, etc.
    - `FailedLoginAttemptsBeforeBan` - how many failed logins before banning an ip address.
    - `BanTime` - the time to ban an ip address in `DD:HH:MM:SS` format (days, hours, minutes and seconds, 0 padded). `00:00:00:00` to ban forever. Be aware that banning forever will constantly grow the firewall rules, so watch out for performance and/or memory issues.
    - `ClearBannedIPAddressesOnRestart` - whether to remove all banned ip addresses from the ipban database and firewall upon startup of the service. This can be useful if you ban forever and only want to reset things manually.
    - `ExpireTime` - Remove failed logins that have not yet been banned after this time in `DD:HH:MM:SS` format (days, hours, minutes and seconds, 0 padded). `00:00:00:00` to never forget a failed login.
    - `CycleTime` - how often to run processing and housekeeping, in `DD:HH:MM:SS` format (days, hours, minutes and seconds, 0 padded). IPBan will ban ip addresses, forget failed logins, etc. every cycle. Log parsing and event viewer parsing happens in a separate thread and queues up entries immediately, which are then processed in bulk on every cycle.
    - `MinimumTimeBetweenFailedLoginAttempts` - The minimum time between failed login attempts for an ip address to increment the ban counter, in `DD:HH:MM:SS` format (days, hours, minutes and seconds, 0 padded). This is useful when you have a number of log parsing or event viewer parsing matches but you want to aggregate them over a short time span. The default is 1 second. For example a failed `RDP` login might match several event log filters at once, but you would only want to count it as 1 failed login.
    - `MinimumTimeBetweenSuccessfulLoginAttempts` - same as `MinimumTimeBetweenFailedLoginAttempts` but for successful logins.
    - `FirewallRulePrefix` - the firewall rule prefix. You can come up with your own or leave as the default. It is recommended to suffix this rule prefix with an underscore, i.e. `'IPBan_'`