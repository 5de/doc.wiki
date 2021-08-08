# `wlroots`

```
udev_enumerate_add_match_subsystem(en, "drm");
udev_enumerate_add_match_sysname(en, "card[0-9]*");
udev_enumerate_scan_devices(en);
```
-> ... -> 
```
device_enumerator_scan_devices();
```
??? udev runtime stuff ??? is_initialized?