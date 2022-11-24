Welcome to the arttime wiki!

# Render art more accurately
The repository of arttime has different kinds of text art: 
1. ASCII
2. ASCII-colored
3. ANSI-unicode
4. Unicode
5. Unicode-colored

Each art type has different set of requirements to render well in a a modern unix terminal. Though one can make a configuration change to their terminal to be able to render all text art from arttime's repository well, while also continuing to use terminal for what it is originally meant — getting work done. A description on what steps are needed to achieve that result will be added here shortly.

# Dependencies
arttime is meant to work with _**"zero dependencies"**_, or approximately so. All one needs is zsh (>=5.7) to start using arttime. Some features like desktop notifications and sounds work out of the box on macOS, and well-configured Desktop Environment (DE) of Linux and BSD Unixes. For Linux or BSD Unix DEs that are not fully setup yet, users would need 1-2 additional packages installed on their system.

How to test if you have a dependency?
Open terminal, and run ``which <dependency_name>``. So, you would run ``which zsh`` to see if it returns path to ``zsh``. ``zsh --version`` to check if version is equal to or greater than 5.7. ``which paplay`` to see if it returns path to Pulse Audio's paplay, ``which pw-play`` to check if pipewire is installed or ``which ogg123`` to check if vorbis-tools is installed. ``which notify-send`` to check if libnotify's notify-send binary is installed. ``which less`` to check if ``less`` is installed. If you don't find your OS-specific commands to install dependencies on this page, check arttime discussions: [Linux dependency installation](https://github.com/poetaman/arttime/discussions/22), [Unix dependency installation](https://github.com/poetaman/arttime/discussions/23), or [Windows WSL support](https://github.com/poetaman/arttime/discussions/24).

You could also first try installing and running arttime, check [arttime installation steps](https://github.com/poetaman/arttime#installation).

## macOS
_**Zero dependencies, works out of the box.**_

## Linuxes
* ``zsh`` (>=5.7) to get arttime running
* ``vorbis-tools`` to get sounds (needed only if pulseaudio or pipewire are not installed, though recommend as a fallback to have anyway)
* ``notify-send`` to get desktop notifications
* ``less`` to navigate help pages, though arttime would fallback on ``more`` which should be preinstalled on every unix system

Note to all Linux package maintainer: If you are drafting an arttime package for Linux, add only 3 dependencies for it: 1) zsh (to get it up and running), 2) vorbis-tools (provides ``ogg123`` to play sounds irrespective of sound server), and 3) libnotify-bin (or equivalent that provides command ``notify-send`` to get desktop notifications). The reason to not add sound servers like pulseaudio or pipewire is dependency is that a user might switch sound servers over time, and that shouldn't conflict with arttime.

To contribute your Linux's distribution-specific installation instructions, please comment on [Linux dependency installation](https://github.com/poetaman/arttime/discussions/22)

### Debian
* ``zsh``: ``apt install zsh``
* ``vorbis-tools``: ``apt install vorbis-tools`` (not strictly needed as pulseaudio is preinstalled, though recommend as a fallback to have anyway)
* ``notify-send``: ``apt install libnotify-bin``
* ``less``: ``apt install less``

### Kali
_**Zero dependencies, works out of the box.**_

## Unixes
* ``zsh`` (>=5.7) to get arttime running
* ``vorbis-tools`` to get sounds (needed only if pulseaudio or pipewire are not installed, though recommend as a fallback to have anyway)
* ``notify-send`` to get desktop notifications
* ``less`` to navigate help pages, though arttime would fallback on ``more`` which should be preinstalled on every unix system

Note to all Unix package maintainer: If you are drafting an arttime package for Unix, add only 3 dependencies for it: 1) zsh (to get it up and running), 2) vorbis-tools (provides ``ogg123`` to play sounds irrespective of sound server), and 3) libnotify-bin (or equivalent that provides command ``notify-send`` to get desktop notifications). The reason to not add sound servers like pulseaudio or pipewire is dependency is that a user might switch sound servers over time, and that shouldn't conflict with arttime.

To contribute your Unix flavor-specific installation instructions, please comment on [Unix dependency installation](https://github.com/poetaman/arttime/discussions/23)

## Windows WSL
* ``zsh`` (>=5.7) to get arttime running (un-tested)
* ``??`` to get timer sounds (un-tested)
* ``???`` to get desktop notifications (un-tested)
* ``less`` to navigate help pages, though arttime would fallback on ``more`` which should be preinstalled on every unix system

arttime needs volunteer to test it under WSL on Windows, I do not have access to a system on which WSL would run. Feel free to drop a note in [Windows WSL support](https://github.com/poetaman/arttime/discussions/24).