`ninja-dev-cli` is a wrapper for various build tools that outputs snappy and deb packages, ready for deployment on the Sphere

Make sure you have docker and golang installed on your machine. Use `wget -qO- https://get.docker.com/ | sh` to download and install Docker for your operating system. Use [[boot2docker|https://github.com/boot2docker/boot2docker]] for Mac and Windows

To use the dev-cli, simply run`go get github.com/ninjasphere/ninja-dev-cli/ninja` to get and build the ninja binary. Then simply call

`cd /path/to/yourdriver`
`/path/to/ninja-dev-cli/ninja/ninja build .`

The first build will take a LONG time (it has to download a few docker images, so use a fast internet connection with lots of data, because you'll need 1gb or more. If installation fails, restart your system and try the command again.

After the first build, subsequent builds shouldn't take as long, and will output some various binaries in your folder. See [[this post|https://discuss.ninjablocks.com/t/beta-preview-ninja-sphere-cli-for-building-packaging-apps-drivers/3400]] and [[this blog post|http://blog.ninjablocks.com/updates/setting-up-your-ninja-sphere-development-environment/]] for more information

There is currently a bug (as of 27-05-15) where the app doesn't copy and compile `files` in `package.json` when building deb files. A pull request has been made, but in the meantime, checkout `github.com/grayda/ninja-dev-cli` and use that. Paths for deb files are also hard-coded to /opt/ninjablocks. This has been fixed in the pull request. 

**NB: If your driver starts with "driver-", the resulting snap or deb file will install to `/opt/ninjablocks/drivers`. Anything else will install to `/opt/ninjablocks/apps`. @Grayda is working on a pull request to override this, plus a way to override the installation folder (to something more suitable, like /data/sphere/user-autostart)**