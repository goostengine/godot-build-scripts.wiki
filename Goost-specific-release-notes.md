The following are some important (internal) release notes used to build customized Godot builds with [Goost](https://github.com/goostengine/goost) extension.

## build.sh

Disable security-enhanced Linux features, otherwise may crash podman:
```sh
sudo setenforce 0
```
If building on laptop, make sure to disable sleep/suspend/hibernation for long-running builds, change those back once the builds are done:
```sh
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target
```
Do make sure that wine is properly configured, both while building containers and using build scripts, otherwise Windows mono builds may silently fail:
```sh
sudo systemctl stop systemd-binfmt
sudo bash -c 'echo ":windows:M::MZ::/usr/bin/wine:" > /proc/sys/fs/binfmt_misc/register'
sudo bash -c 'echo ":windowsPE:M::PE::/usr/bin/wine:" > /proc/sys/fs/binfmt_misc/register'
sudo systemctl start systemd-binfmt
```


May consider a new builder https://github.com/godotengine/godot-build-scripts/pull/31, but not recommended due to Python issues with long-running scripts.

## build_release.sh

The version should look like this:

```sh
./build-release.sh -v 3.3-stable.goost_v1.0-stable -t 3.3.stable
```

Make sure the export template version uses dots, otherwise they will fail to install!

See also: https://github.com/godotengine/build-containers/issues/74.