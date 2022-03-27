Having errors with AhMyth is most likely something that most AhMyth users are familiar with, this Wiki page # ## aims to troubleshoot those errors in order to help people understand why they are happening so they can fix them.
# Known Issues
- `Running as root without '--no-sandbox' is not supported`
- `libva error: vaGetDriverNameByIndex() failed with unknown libva error, driver_name = (null)`
- `Adding source ip:port failed`
- `Decompiling Failed`
- `Reading Launcher Activity Failed`
- `Cannot find the launcher activity, Try the other binding method`
- `Building Failed`
- `Signing Failed`
#
# Solutions
### *Running as root without --no-sandbox is not supported*

This happens because you are trying to start AhMyth as root, and by default chrome-sandbox does not allow applications to start as root outside of the chrome-sandbox for security reasons.

To run AhMyth as root just run the following command

    $ npx electron ./app --no-sandbox start
#
### *libva error: vaGetDriverNameByIndex() failed with unknown libva error, driver_name = (null)*

This is happening because you are running the wrong electron version, AhMyth needs electron v9.4.4 to operate properly, run the command below to fix the issue

    npm uninstall electron && npm uninstall -g electron && npm install -g electron@9.4.4
#
### *Adding source ip:port failed*


