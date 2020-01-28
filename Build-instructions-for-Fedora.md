This is the simplest way to build and install darktable source from git master on Fedora (confirmed on 31).

# Required Dependencies
	
~~~~
sudo dnf install cmake gcc-c++ intltool gtk3-devel libxml2-devel lensfun-devel librsvg2-devel sqlite-devel libcurl-devel libjpeg-turbo-devel libtiff-devel lcms2-devel json-glib-devel exiv2-devel pugixml-devel libxslt lua lua-libs lua-devel
~~~~

# Optional Dependencies
	
~~~~
sudo dnf install libgphoto2-devel OpenEXR-devel libwebp-devel flickcurl-devel openjpeg-devel openjpeg2-devel libsecret-devel GraphicsMagick-devel osm-gps-map-devel colord-devel colord-gtk-devel cups-devel python3-jsonschema	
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