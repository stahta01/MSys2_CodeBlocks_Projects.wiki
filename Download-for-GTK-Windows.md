Note: These directions were based on [Download for Windows](https://www.gtk.org/download/windows.php)

Note: These instructions are intended for developers wanting to develop applications based on GTK+, not for end-users.

Requirements
Windows version

GTK+ requires Windows Vista or later.

For older versions of Windows, you should do a custom build of older versions of GLib and GTK+.
Installing GTK+ and its dependencies

The easiest way to install GTK+ and its dependencies in binary form is through the MSYS2 project. MSYS2 provides a UNIX-like development environment for Windows. It provides packages for many software applications and libraries, including the GTK+ stack. These packages are installed using the pacman package manager.

Note: in the following steps, we'll assume you're using a 64-bit Windows. Therefore, the package names include the x86_64 architecture identifier. If you're using a 32-bit Windows, please adapt the instructions below using the i686 architecture identifier.

Step 1: Install MSYS2

Download the MSYS2 installer that matches your platform and follow the installation instructions.
Step 2: Install GTK+3 and its dependencies

Open a MSYS2 shell, and run:
pacman -S mingw-w64-x86_64-gtk3

Step 3 (optional): Install build tools

If you want to develop a GTK+3 application in other languages like C, C++, Fortran, etc, you'll need a compiler like gcc and other development tools:
pacman -S mingw-w64-x86_64-gcc
