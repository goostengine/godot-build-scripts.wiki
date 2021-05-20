The following are some important release notes used to build customized Godot builds with [Goost](https://github.com/goostengine/goost) extension.

```sh
# Disable security-enhanced Linux features, otherwise may crash podman.
sudo setenforce 0

# If building on laptop, make sure to disable sleep/suspend/hibernation for long-running builds.
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

See also: https://github.com/godotengine/build-containers/issues/74.