# Open City Toolkit User Manual

## 1 Introduction
The Open City Toolkit was developed in cooperation between the CityScienceLab of the HafenCity University Hamburg (HCU) and Deutsche Gesellschaft für Internationale Zusammenarbeit GmbH (GIZ) in India and Ecuador. It is an open source tool and the software for this project is based entirely on open source components. 

The Open City Toolkit is a web-based geographic information system (GIS) for multi-touch tables that is optimised for the use by non-GIS-experts. It supports integrated and participatory urban planning processes, fostering dialogue between governments and citizens and exchange of knowledge and data between government departments.

The main functionality of the Open City Toolkit is to visualise and analyse complex urban data, jointly among local practitioners and with citizens.

Figure 1 gives an overview of the interface.

The workflow of the Open City Toolkit follows the logic of a regular GIS work session. First, the user provides a ‘basemap’ which contains the basic map layers of the area of concern. Then, the user sets the selection area in which computations will take place. 

Figure 2 illustrates the overall workflow of the tool. It describes the basic settings that need to be done before running each module. The detailed instructions for running each module are provided in the module section of this manual. 

## 2 Settings

### 2.1 Basemap
A 'basemap' is a set of map layers that serves as a basis for the analytic works. 

It needs to be set before conducting any operations in the Open City Toolkit because the basemap layers are needed in later calculations.

The basemap contains the road networks, buildings and water lines of the geographic area of concern. These three map layers are extracted from an OpenStreetMap file uploaded by the user.

To **set the basemap**, click on ‘Set basemap’ from the Settings menu.

A message will show in the message panel to inform the user if a basemap already exists and ask if the user wants to set a new basemap. Click ‘Yes’ to confirm.

It is then required to upload an .osm file as the new basemap. 

To download an .osm file, the user needs to:
1. Navigate to openstreetmap.org. 
2. Click on the ‘Export’ button at the top
3. Find in the world map the area that he/she wants to work on
4. Click on Manually select a different area in the left panel
5. Press and drag the cursor on the map to select the area of concern
6. Click on ‘Overpass API’ in the left panel and the download should start in a few seconds.
7. Rename the downloaded file to .osm. For example, if the file name is ‘map’, rename it to ‘map.osm’.

When the download is complete, the user clicks on the ‘Choose file’ button in the Open City Toolkit, selects the .osm file and clicks on ‘Submit’ to upload the file. For a file containing the area of a medium-sized city this process will take roughly 10 seconds, but it could take longer if the file is particularly large.

In order to view the area of the uploaded basemap, the layer “Basemap bounding box” can be activated in the layer switcher.

The workflow diagram in Figure 3 describes how to add a basemap:

### 2.2 Map layer 
A 'map layer' is a geodata file containing geographic features related to a specific topic. It is different from the basemap, which is a general-purpose map. 

In order to conduct analyses on certain topics, the user first uploads an appropriate map layer into Open City Toolkit. Unlike the basemap, many map layers can be stored in the Open City Toolkit system at the same time. Usually, these map layers need to be prepared by GIS experts in the user’s organization, based on the available data.




 


