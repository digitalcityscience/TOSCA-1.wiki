# Troubleshooting

**Table of contents**

[1.1 Build errors](#11-Build-errors)
> [1.1.1 “Dockerfile: no such file or directory”](#111-Dockerfile-no-such-file-or-directory)
> 
> [1.1.2 Error downloading sources](#112-Error-downloading-sources)
> 
> [1.1.3 Error running “apt-get”](#113-Error-running-apt-get)

[1.2 Runtime errors](#12-Runtime-errors)
> [1.2.1 Frontend errors](#121-Frontend-errors)
> 
> [1.2.2 Backend errors](#122-Backend-errors)
> 
> [1.2.3 GeoServer errors](#123-GeoServer-errors)

[1.3 Folder structure](#13-Folder-structure)




## 1.1 Build errors

The Docker image is configured in a way that the chance of errors is reduced to a minimum. However, various issues may occur.
If building the image (“docker build” command) fails, there may be several reasons for it.

### 1.1.1 “Dockerfile: no such file or directory”

You must run the build command from the same directory that contains the Dockerfile, or provide the correct path in the command, e.g.:

`docker build -t oct <directory/containing/Dockerfile>`

### 1.1.2 Error downloading sources

It is required to download a large amount of software packages, including a Debian base system, GeoServer, GRASS, Node.js, and others. Especially the GeoServer download is known to be slow, so make sure your internet connection is stable. If any of the downloads fails, simply restarting the build process is worth a try. If the GeoServer download fails repeatedly, you may have to change the download URL in the “Dockerfile” and try again (find an alternative download mirror [here](https://sourceforge.net/projects/geoserver/files/GeoServer/)).

### 1.1.3 Error running “apt-get”

When the build process errors during an execution of “apt-get”, it may be due to the caching of previous build steps and the apt package lists being out of sync. In this case rebuild the image using the “--no-cache” option:

`docker build --no-cache -t oct .
`
## 1.2 Runtime errors

Several problems may occur while running the app, i.e. while creating the container (“docker run” command), while restarting it (“docker start” command) or while using the application.


### 1.2.1 Frontend errors

Frontend errors may occur any time during usage of the tool and can have various effects. For debugging such errors, the browser’s developer tools can be helpful. Open the developer tools by pressing F12 and check the “Console” tab for error messages. Also check the “Network” tab (you may have to reload the page) to see if any requests fail.
If a frontend error cannot be mitigated by reloading the page or re-running a module, it is likely that it can only be fixed by a developer.
If you experience a behavior of the app that is likely a bug, please report it on Github.

### 1.2.2 Backend errors

Typically, when an error occurs within the backend it is displayed in the bottom left corner of the screen, similar to “Error: Some error message here”. The error message often gives an indication to what has gone wrong in the backend, but it may as well be uninformative. In order to dig deeper into the possible reasons for the error, it can be helpful to read the complete logs that were written at the time of the failure. All output is logged to standard output if the container has been started without the “-d” option; otherwise it can be retrieved using the “docker logs oct” command.

If such an error message occurs, please report the error to your developer team or directly on the [Github issues page](https://github.com/citysciencelab/open-city-toolkit/issues).

### 1.2.3 GeoServer errors

It is possible that error messages are shown in the GeoServer admin panel and/or written to the logfile. The log file is located in “geoserver_data_dir/logs/geoserver.log”.

Most GeoServer errors are caused by misconfiguration of data stores, layers, or styles. If you only use the GeoServer admin interface to change the configuration, it should not be likely that errors occur. Errors are more likely to occur when you – consciously or not – modify the configuration files, which are located in `geoserver_data_dir`, directly.

Also remember that the `geoserver_data_dir/data` directory has to contain the actual data files that are used by the system.

## 1.3 Folder structure

Check if the following folders and files exist in your OCT container.

| Folder  | Description |
| ------------- | ------------- |
| 📂 data_from_browser  | destination for files sent from the client to the server  |
| 📂 geoserver_data_dir  | GeoServer data directory containing data and configuration (mounted volume)  |
| ├  📂 data  |   directory containing geodata sources: Geopackage, GeoJSON, TIFF, etc. (make sure this directory exists and is writable!)  |
| ├  📂 styles  |   style definitions (more styles can be found in workspaces)  |
| └  📂 workspaces  |    GeoServer workspaces (default: “raster” and “vector”). Each workspace directory contains multiple subdirectories, one for each data store.  |
| 📂 grass  |    GRASS “database directory” (mounted volume)  |
| ├  📂 global  |    GRASS “location” containing datasets used by modules (make sure this directory exists and is writable!)  |
| ├  📂 metadata  |    directory for metadata files  |
| ├  📂 skel  |    template for module mapsets  |
| ├  📂 skel_permanent  |    template for the PERMANENT mapset  |
|  └  📂 variables  |     intermediate values used in computations  |
| 📂 output   |     PDF results (mounted volume; make sure this directory exists and is writable!)  |
| 📂 webapp   |     Node.js app root directory  |
| ├  📂 node_modules   |     external dependencies (installed during build)  |
| ├  📂 public   |     static files  |
| ├  📂 scripts   |    processing scripts, modules  |
| └  📂 views    |    client-side templates, scripts, and styles  |           


                     
               


                




