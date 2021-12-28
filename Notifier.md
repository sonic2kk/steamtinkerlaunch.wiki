# [Notifier](https://github.com/frostworx/steamtinkerlaunch/wiki/Notifier)

**steamtinkerlaunch** does multiple things in the background.
For notifying about the most important ones *(like f.e. download start/stop)*
a system notifier is used.
The used notifier and its command line parameters can be configured in the [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Global-Menu)
_(default is `notify-send` using the **steamtinkerlaunch icon**)_

Enable `USENOTIFIER` in the [Global Menu](https://github.com/frostworx/steamtinkerlaunch/wiki/Global-Menu) to show those messages

For testing the configured notifier, **steamtinkerlaunch** accepts the `noty` command line parameter _(with optional 2nd parameter for the shown text message)_
f.e.
`steamtinkerlaunch noty "Polyommatus dorylas"`
