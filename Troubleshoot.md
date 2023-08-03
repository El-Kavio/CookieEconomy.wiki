[[Home]](https://github.com/El-Kavio/CookieEconomy/wiki)

> **If your problem is not listed below [open an issue](https://github.com/El-Kavio/CookieEconomy/issues)**

### Table of contents
* [`/trigger <arg>_CE` not working](https://github.com/El-Kavio/CookieEconomy/wiki/Troubleshoot/#trigger-not-working)
* [`/trigger Work_CE` not working anymore](https://github.com/El-Kavio/CookieEconomy/wiki/Troubleshoot/#triggered-work-too-much)
***

## Trigger not working

`/trigger <arg>_CE` not working

Probable cause: You did `/trigger <arg>_CE set <amount>` instead of `/trigger <arg>_CE`
> Reminder: only use `/trigger <arg>_CE set <amount>` with `<arg>` being `Bet`

**Look at the list of [trigger commands](https://github.com/El-Kavio/CookieEconomy/wiki/trigger-commands) to see if it has no relation with time.**

### How to fix

Try doing `/trigger <arg>_CE set 0` and your `/trigger <arg>_CE` should work, if not [open an issue](https://github.com/El-Kavio/CookieEconomy/issues).

***

## Triggered Work too much

`/trigger Work_CE` not working anymore

Probable cause: You did `/trigger Work_CE` thrice or more in the same hour interval.
> Reminder: Once you did `/trigger Work_CE` you have to wait an hour to get your Cookie money.

### How to fix

Try doing `/trigger Work_CE set 0` and make an OP do `/tag <player> remove working`
> Don't do `/trigger Work_CE` thrice or more in the same hour interval next time.<br>
> If you did the command twice in the same hour interval, it's ok there is a security for this case.


