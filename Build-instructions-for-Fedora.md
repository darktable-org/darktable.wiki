This is the simplest way to build and install darktable source from git master on Fedora (confirmed on 31).

# Source Code

~~~~
git clone https://github.com/darktable-org/darktable.git
cd darktable
~~~~

# Dependencies
	
~~~~
sudo dnf builddep darktable
~~~~

# Build Command

~~~~
./build.sh --prefix /opt/darktable --build-type Release
~~~~

# Install

When done compiling, you will get a note about the install command. Example:

~~~~
sudo cmake --build "/home/jdoe/Code/darktable/build" --target install -- -j16
~~~~

# Desktop integration

For desktop integration with Gnome, simply create two symbolic links.
~~~~
sudo ln -s /opt/darktable/share/applications/darktable.desktop /usr/share/applications/darktable.desktop
sudo ln -s /opt/darktable/share/icons/hicolor/scalable/apps/darktable.svg /usr/share/pixmaps/darktable.svg
~~~~