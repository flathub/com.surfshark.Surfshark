## Wayland support
The app runs natively on Wayland when the session is Wayland, and on X11 otherwise. No extra options are needed.

To force X11 (XWayland) on a Wayland session:
```sh
flatpak override --user --nosocket=wayland --socket=x11 --env=XDG_SESSION_TYPE=x11 com.surfshark.Surfshark
```

All three options are needed. Removing the Wayland socket alone stops the app from starting on a Wayland session.

To revert (this clears every override set for the app):
```sh
flatpak override --user --reset com.surfshark.Surfshark
```

## Other resources
Check our privacy policy: https://surfshark.com/privacy
Check our ToS: https://surfshark.com/terms-of-service
