# Troubleshooting

## 5.1 Build errors

The Docker image is configured in a way that the chance of errors is reduced to a minimum. However, various issues may occur.
If building the image (“docker build” command) fails, there may be several reasons for it.

### 5.1.1 “Dockerfile: no such file or directory”

You must run the build command from the same directory that contains the Dockerfile, or provide the correct path in the command, e.g.:

`docker build -t oct <directory/containing/Dockerfile>`

### 5.1.2 Error downloading sources

It is required to download a large amount of software packages, including a Debian base system, GeoServer, GRASS, Node.js, and others. Especially the GeoServer download is known to be slow, so make sure your internet connection is stable. If any of the downloads fails, simply restarting the build process is worth a try. If the GeoServer download fails repeatedly, you may have to change the download URL in the “Dockerfile” and try again (find an alternative download mirror [here](https://sourceforge.net/projects/geoserver/files/GeoServer/)).
