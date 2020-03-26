**Q:** Why am I seeing additional failed login attempts after a ban?  
**A:** When a determined hacker is attacking rapidly, additional attacks might sneak through before the firewall rule has finished updating. These failures will show up on the next cycle as a failed login attempt.

**Q:** How do I format timestamps from the ipban.sqlite database?  
**A:** `SELECT strftime('%Y-%m-%d-%t', BanDate / 1000, 'unixepoch') FROM IPBan`