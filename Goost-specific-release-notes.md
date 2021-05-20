The following are some important (internal) release notes used to build customized Godot builds with [Goost](https://github.com/goostengine/goost) extension.

```sh
# Disable security-enhanced Linux features, otherwise may crash podman.
sudo setenforce 0

# If building on laptop, make sure to disable sleep/suspend/hibernation for long-running builds.
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
# Change those back once the builds are done.
sudo systemctl unmask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

May consider a new builder https://github.com/godotengine/godot-build-scripts/pull/31, but not recommended due to Python issues with long-running scripts.

### build_release.sh

The version should look like this:

```sh
./build-release.sh -v 3.3-stable.goost_v1.0-stable -t 3.3.stable
```

Make sure the export template version uses dots, otherwise they will fail to install!

See also: https://github.com/godotengine/build-containers/issues/74.