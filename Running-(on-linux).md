# TerraM4KC Supports Linux Now!
This guide shows you how to run ***__TerraM4KC__*** On Linux. (Only tested on Ubuntu 22.04 and WSL running Ubuntu 26.04)

## Guide
1. Install SDL2 On your system (i haven't bundled the libraries on the artifact, but i will soon) by running:
```
sudo apt update
sudo apt install libsdl2-2.0-0 libsdl2-image-2.0-0 libsdl2-net-2.0-0
```
2. Grab the linux artifact [here](https://github.com/rmcvxzzs-stuffs/terram4kc/actions/runs/28774813206) (YOU MUST BE LOGGED IN ON GITHUB!!!)
3. Open a fresh new tab of your favorite terminal, mount it to the folder/drive that has the ***__TerraM4KC__*** executable (mainly named `m4kc`), and type `./m4kc`.

Congrats! now you got ***__TerraM4KC__*** running on leeenucks!<br>
***READ BELOW, NOW.***

## Discovered Issue(s)
These issue(s) haven't been fixed tho, and the issues only exists on the linux build.

- Capture mouse option will revert the camera movement and does not actually capture your mouse
- Fullscreen only makes the actual screen smaller, and removes the menu button's hitbox