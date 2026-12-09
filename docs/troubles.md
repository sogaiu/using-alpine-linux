# Troubles

* Sound does not appear to work after resuming if attempted via
  dbus(?) - at least via gui suspend button in xfce.
  
  `doas zzz` doesn't appear to have the issue.  It turns out that just
  writes a string to `/sys/power/state`...it looks like a request for
  suspending, if done through `xfce4-session-logout --suspend`,
  results in a dbus request and somehow whatever happens as a result
  is not the same as what `zzz` does.

  Research revealed that there is a setting for elogind that seems
  inappropriate (at least for the machine being tested on).  Changing
  the existing default setting of `SuspendMode` to blank / empty
  (i.e. `SuspendMode=`), seems to fix things.  This setting has a
  non-blank default value and it can be overridden by changing a
  setting in a file that lives under `/etc/elogind/sleep.conf.d/`.

  The following comment seemed in line with this:

  https://github.com/elogind/elogind/issues/232#issuecomment-1137599958

  It looks like in more recent versions, the `SuspendMode` setting was
  removed from the configuration file mentioned above.  Not sure if
  that fixes things for the case being tested though...

  Tracking this down was work because of all of the indirection.

  Suspend background info:

    https://github.com/elogind/elogind/issues/180

* Maximum battery charge level setting

  The kernel's lg-laptop driver doesn't detect one of the model
  properly.  patching the detection was sufficient to get things
  working.
  
  Created a custom kernel based on the main/linux-lts aports package.
  
