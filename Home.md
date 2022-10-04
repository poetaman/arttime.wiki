Welcome to the arttime wiki!
# Installation dependencies
arttime is meant to work with _**"zero dependencies"**_, or approximately so. All one needs is zsh (>=5.8) to start using arttime. Some features like desktop notifications and sounds work out of the box on macOS, and well-configured Desktop Environment (DE) of Linux and BSD Unixes. For Linux or BSD Unix DEs that are not fully setup yet, users would need 1-2 additional packages installed on their system.

How to test if you have a dependency?
Open terminal, and run ``which <dependency_name>``. So, you would run ``which zsh`` to see if it returns path to ``zsh``. ``zsh --version`` to check if version is equal to or greater than 5.8. ``which paplay`` to see if it returns path to Pulse Audio's paplay. ``which notify-send`` to check if libnotify's notify-send binary is installed. If not then search the web on how to install these dependencies on your operating system.

You could also first try installing and running arttime, check [arttime installation steps](https://github.com/poetaman/arttime#installation).

## macOS
_**Zero dependencies, works out of the box.**_

## Linuxes
* ``zsh`` (>=5.8) to get arttime running
* ``paplay`` to get timer sounds
* ``notify-send`` to get desktop notifications

PRs are welcome for specific package-manager installation commands for your distro of Linux. Create a subheading here, and put the commands in a bullet list like for Debian below.

### Debian
* ``zsh``: ``apt install zsh``
* ``paplay``: pre-installed!
* ``notify-send``: ``apt install libnotify-bin``

## Unixes
* ``zsh`` (>=5.8) to get arttime running
* ``paplay`` to get timer sounds
* ``notify-send`` to get desktop notifications

PRs are welcome for specific package-manager installation commands for your flavor of Unix (BSD or other). Create a subheading here, and put the commands in a bullet list like for Debian above.

## Windows WSL
* ``zsh`` (>=5.8) to get arttime running (un-tested)
* ``??`` to get timer sounds (un-tested)
* ``???`` to get desktop notifications (un-tested)

arttime needs volunteer to test it under WSL on Windows, I do not have access to a system on which WSL would run. Feel free to drop a note in [arttime discussions](https://github.com/poetaman/arttime/discussions) or [arttime issues](https://github.com/poetaman/arttime/issues), whichever is more appropriate.