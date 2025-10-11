## Installation
first and foremost, this pack is made for the [Prism Launcher](https://prismlauncher.org/), other launchers are not supported (you might be able to make it work, but we won't be able to help you!). the recommended way to import them is by pressing add instance, selecting import on the left, and pasting in the main branch url listed below. alternatively, you can download the zip at the link and drag it into the prism window! if that doesn't work for you, you could also download the pack from the [releases page](https://github.com/ChloeTax/hexxy4/releases/tag/0.0.1). be sure to pick the latest version when joining the server!

the pack also makes use of [packwiz](https://packwiz.infra.link/) to automagically download and update mods for the pack. this means that when you first import it into Prism, it'll be empty; it'll download all the required mods and then prompt you to toggle the optional ones. this's a list of clientside mods that you can toggle before each launch (if we update the optional mods list, it'll prompt you to toggle them again, otherwise it'll give you an option to re-pick manually).

main branch: https://hexxytest.hexxy.media/packdownload/hexxy4.zip, dev branch (unstable): https://hexxytest.hexxy.media/packdownload/hexxy4-dev.zip

## networking
wip

we have raknetify, it's not default, as it may not let you join with all network configurations

but it should help a lot if you have poor network conditions

you can enable it in the optional mods, and then connect to

`raknet;hexxytest.hexxy.media` (main)

`raknet;hexxytest.hexxy.media:35565` (dev)

to use it

## Common Problems

### No java

if your log ends with something like

```
Running Pre-Launch command: -jar packwiz-installer-bootstrap.jar https://hexxytest.hexxy.media/pack/main/pack.toml
The process failed to start.
Pre-Launch command failed with code 0.
```
(notice the lack of `java` before `-jar`)

it means prism doesn't know the path to your java install

on the modpack, you can click `Edit > Settings > Java` and then either `Auto-detect...` and select your java install, or if that doesn't work, select `Download Java` and choose a version to use for the pack

## Uncommon Problems

### Blank screen on arch
https://github.com/ChloeTax/hexxy4/issues/251

<img width="503" height="295" alt="image" src="https://github.com/user-attachments/assets/78de64b3-9579-4f26-9e42-46e50f862d92" />

Seems to be a known packwiz issue https://github.com/packwiz/packwiz-installer/issues/33

Adding environment variable _JAVA_AWT_WM_NONREPARENTING=1 fixes it


### Prism launch fail
it's only happened once, but if you get logs that look like
```
Prism Launcher version: 9.4 (archlinux)
Instance update failed because: Component metadata update task failed while downloading from remote server:
One or more subtasks failed
```
then try updating prism

