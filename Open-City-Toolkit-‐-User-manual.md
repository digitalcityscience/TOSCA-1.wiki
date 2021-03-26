# Open City Toolkit User Manual

**Table of contents**

**[1 Introduction](#1-introduction)**


**[2 Settings](#2-Settings)**
> [2.1 Basemap](#21-Basemap)
> 
> [2.2 Map layer](#22-Map-layer) 
> 
> [2.3 Selection](#23-Selection) 
> 
> [2.4 Resolution](#24-Resolution)

**[3 Modules](#3-Modules)**
> [3.1 Calculate time map](#31-Calculate-time-map)
> 
> [3.2 Query area](#32-Query-area) 
> 
> [3.3 Cotopaxi eruption scenarios](#33-Cotopaxi-eruption-scenarios) 

**[4 Map tools](#4-Map-tools)**

**[5 Workshops with the Open City Toolkit](#5-Workshops-with-the-Open-City-Toolkit)**



## 1 Introduction
The Open City Toolkit was developed in cooperation between the CityScienceLab of the HafenCity University Hamburg (HCU) and Deutsche Gesellschaft für Internationale Zusammenarbeit GmbH (GIZ) in India and Ecuador. It is an open source tool and the software for this project is based entirely on open source components. 

The Open City Toolkit is a web-based geographic information system (GIS) for multi-touch tables that is optimised for the use by non-GIS-experts. It supports integrated and participatory urban planning processes, fostering dialogue between governments and citizens and exchange of knowledge and data between government departments.

The main functionality of the Open City Toolkit is to visualise and analyse complex urban data, jointly among local practitioners and with citizens.


**Figure 1- An overview of the user interface**

[[images/7.jpg]]

The workflow of the Open City Toolkit follows the logic of a regular GIS work session. First, the user provides a ‘basemap’ which contains the basic map layers of the area of concern. Then, the user sets the selection area in which computations will take place. 

Figure 2 illustrates the overall workflow of the tool. It describes the basic settings that need to be done before running each module. The detailed instructions for running each module are provided in the [module](https://github.com/citysciencelab/open-city-toolkit/wiki/Open-City-Toolkit-%E2%80%90-User-manual#3-modules) section of this manual. 

**Figure 2- An overview of the work-flow**

[[images/8.jpg]]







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


**Figure 3- Work-flow to add a base-map**

[[images/12.jpg]]


### 2.2 Map layer 
A 'map layer' is a geodata file containing geographic features related to a specific topic. It is different from the basemap, which is a general-purpose map. 

In order to conduct analyses on certain topics, the user first uploads an appropriate map layer into Open City Toolkit. Unlike the basemap, many map layers can be stored in the Open City Toolkit system at the same time. Usually, these map layers need to be prepared by GIS experts in the user’s organization, based on the available data.

To **add a map layer**, the user clicks on ‘Add layer’ from the ‘Settings’ menu. Next, he/she clicks on ‘Choose File’ to choose a geodata file, then clicks on ‘Submit’ to add the layer. The system accepts files in GeoPackage (.gpkg), GeoJSON (.geojson) and OSM XML (.osm) format. Depending on the file size, this process may take some time.

### 2.3 Selection

A ‘selection’ is a selected part of the available basemap area, for example, a district of the city. Calculations will only be performed for this selection. 

The user sets a selection before conducting any operations in the Open City Toolkit. The system can only have one selection at any given time. 

To **set a selection**, the user clicks on ‘Set selection’ from the ‘Settings’ menu and will be asked to define the selection. The user uses the ‘Draw a polygon’ function in the ‘Drawing tool’ to draw a polygon on the map in which he/she wishes to analyse and clicks ‘Save’. When the process is complete, the user should be able to view the selected area by activating the ‘Current selection’ layer in the layer switcher. If not satisfied with the selection, the user repeats the process.

### 2.4 Resolution

Spatial resolution is the precision at which raster-based analyses (e.g., time-map calculation) are performed. The higher the resolution in metres, the lower the quality of the analysis result PDF would be (the lower the definition the result image will have), and by default, the quicker the calculation will be.

Resolution is defined in metres. The user sets a resolution before running the time-map module. The system can only have one resolution at any given time. 

To **set the resolution**, the user clicks on ‘Set resolution’ from the ‘Settings’ menu, types in the value in metres and clicks on ‘Submit’. Usually, for analyses on a city scale, 5-10 metres is a good resolution. However, for analysing a very large area (200 km²), the user may want to choose a resolution of around 50 metres.

## 3 Modules

Modules are computational functions that generate specific analytic results. They are the core features of the Open City Toolkit.

### 3.1 Calculate time map

The ‘Calculate time map’ module creates an isochrone, showing the time it takes to reach any part of the selected area from a ‘start point’. 

The time-map module can calculate the time map for three different transport modes: car, bicycle and by foot. At the start of the module, the user can choose between the three options. 
Please note that the module calculates the time-map on the basis of the existing road network and does not consider bicycling or walking infrastructure. The speeds used for the calculations are averages for the different road types and transport modes, as shown in table 1.

**Table 1- Average road speeds**
&nbsp;
&nbsp;


| Type of road | Automobile | Bicycle | Walking | 
| ----------- | ----------- | ----------- | ----------- |
|  Motorways | 100 | 0 | 0 |
|  Trunk roads | 80 | 0 | 0 |
|  Primary roads | 60 | 12 | 5 | 
|  Secondary roads | 50 | 12 | 5 |  
|  Tertiary roads | 50 | 12 | 5 | 
|  Connecting roads | 50 | 12 | 5 |  
|  Service and track roads | 50 | 12 | 5 | 
|  Residential roads | 40 | 12 | 5 | 
|  Living streets | 10 | 10 | 5 | 
|  Footways | 0 | 5 | 5 | 

&nbsp;
&nbsp;

In case the average speeds in the user’s chosen location are different from the ones used by the system, there is the possibility to adapt the average speeds for all road types and transport modes. This needs to be done by an administrator, who will find instructions in the [administrator's guide](https://github.com/citysciencelab/open-city-toolkit/wiki/Open-City-Toolkit-%E2%80%90-Administrator's-Guide).

As an option, an ‘affected area’ can be defined. An ‘affected area’ is an area where traffic is slowed down (for example, because of a street parade or flooding). 

Remember, the calculation will be carried out within the ‘selection’ area only. Therefore, the ‘start point’ and the ‘affected area’ both need to be within the limits of the ‘selection’ area. To view the current selection, the ‘Current selection’ layer in the layer switcher can be activated. 

Figure 4 is an example of the PDF result, which is the type of output to be expected when using the calculate time-map module. The yellow cross is the startpoint from where the time taken to reach the perimeter of the chosen selection area (shown by the shape of the base-map) is calculated. The irregular quadrilateral is the ‘affected area’. The parts of the road network in green show that these are the fastest parts to access (in roughly three and half minutes, as shown in the legend), while the affected area significantly affects time taken to reach other parts of the selection area due to slowing down of speeds in the affected area. The parts in red show that they take the longest to reach (up to 7 to 9 minutes) and yellow and orange parts take less time in comparison.

**Figure 4- An example of a PDF result of the time map module**

[[images/13.jpg]]
To start the calculation, the user selects ‘Calculate time map’ from the ‘Modules’ menu, clicks ‘Run’, and the guide for each step will appear in the message panel.

Step 1: The user defines the transport mode for the calculation. There is a choice between ‘car’, ‘bike’ and ‘by foot’.

Step 2: The user is required to provide a start point. The ‘circlemarker’ drawing tool should be automatically activated and the user will be able to draw a marker on the map as a start point. 

When the drawing is done, the user clicks ‘Save’ in the message panel.

Step 3:  The user is asked to draw an affected area. This step is optional, so one can either click ‘Skip’ to skip this step or draw an affected area and click ‘Save’. To draw an affected area, the ‘polygon’ drawing tool can be used. After the drawing is done, the user clicks on ‘Save’ to continue.

After the above steps are done, the calculation should start. The time it will take varies from a few seconds to around one minute depending on the ‘resolution’ value and the size of the ‘selection’ area. When the process is complete, the user clicks on the ‘Results’ button at the top of the screen to view the PDF result. Alternatively, he/she can switch on the ‘Road-level time map’ from the layer switcher on the right side to view the results on the map window.


**Figure 5- Work-flow to run the 'calculate time map' module**

[[images/9.jpg]]

While using the time map module, please be aware that the analysis is based on the road network derived from OpenStreetMap data, which may be inaccurate in some places. Please refer to the [base map](https://github.com/citysciencelab/open-city-toolkit/wiki/Open-City-Toolkit-%E2%80%90-Administrator's-Guide#42-base-map) section in the Administrator's manual for more information.

### 3.2 Query area

To query an area means to filter the map features/elements based on some user-defined values. For example, one can query a housing map layer based on the household population and monthly income, and only the houses within the corresponding value range will be returned. 

As in the time map module, the querying calculation will only work on the ‘selection’ area. The user can always reset the selection area if the current selection is not suitable. 

To start the calculation, the user selects ‘Query area’ from the ‘Modules’ menu, and clicks ‘Run’. Step-by-step instructions will start to appear in the message panel.

Step 1: The user will be asked to select a map layer to query. To view the details of each map layer option, one clicks on the map layer name and clicks on the ‘Show attributes’ button and an attribute window will appear. To confirm a map layer selection, one clicks on  ‘Submit’.

Step 2: A query form appears in the message panel. Firstly, the user is presented with a ‘query cluster’ consisting of a query attribute input, a minimum value input and a maximum value input. This example illustrates what these inputs are for:

_Imagine one wants to query a housing map layer. The map layer shows all housing facilities within a city area, and contains information such as household population and household income of each facility. To query all households with the household income between 200 and 3000, one needs to set the query attribute as ‘household income’, minimum value as ‘200’ and maximum value as ‘3000’. The query can only be run with numeric values and not words or letters._

One can add query clusters by clicking on the ‘+’ button, and remove query clusters by clicking on the ‘x’ button on each cluster. One also has to set the logical relation (‘AND’, ‘OR’) between clusters if there is more than one cluster.

After the query clusters are set, the user clicks on ‘OK’ to start the calculation process. When the process completes, a PDF result will appear in the results window.

**Figure 6- Work-flow to run the 'query' module**

[[images/11.jpg]]

### 3.3 Cotopaxi eruption scenarios

This module is designed to help users in Latacunga, Ecuador to identify infrastructure that could be affected by threats of a potential eruption of the Cotopaxi volcano.

There are three types of threats identified: ash fall, lahar flows and lava flows. To start the module, the user selects ‘Cotopaxi eruption scenarios’ from the ‘Modules’ menu and clicks ‘Run’. Step-by-step instructions will appear in the message panel section. 

Figure 7 is an example of an output with the cotopaxi eruption scenarios module. It shows the farmlands potentially affected by lahar flows in the type 5 (lahar) risk zones. In the result, the red striped area is the lahar risk zone, and the polygons with the grey fill are the affected farmlands.

**Figure 7- An example of an output of the cotopaxi eruption scenarios module**

[[images/14.jpg]]

Step 1: The user is asked to choose a type of volcanic threat whose potential impact shall be analysed.

Step 2: One is asked to choose an attribute and a value. Some values are already suggested in the value input section. After choosing the attribute and value, one clicks on ‘submit’.

Step 3: The user is presented with a list of layers to query from. This will include the layers (if any) in the layer switcher and those added by the user through the ‘add layer’ function. After choosing the layer to analyse the effects on, one clicks on ‘Submit’. The PDF results can be viewed in the ‘Results’ window.

**Figure 8- Work-flow to run the 'Cotopaxi eruption scenario' module**

[[images/10.jpg]]


### 4 Map tools

* **Get-feature-info**- The user can click on individual layers and see what the layer contains in detail. For this, the chosen layer needs to be switched on from the layer-switcher (eg. 'Markets and squares'). The user then can click on a polygon from this layer and a pop-up box displaying all the information contained in the chosen polygon will be displayed.

Figure 9 shows an example of what displays when you click on a layer, in this case 'Markets and squares'.

**Figure 9- An example of the 'get-feature-info' map tool**

[[images/15.png]]
&nbsp;
&nbsp;



* **Measuring tool**- This tool allows the user to measure areas drawn on the map. The process of using the measuring tool is similar to drawing a [selection area](https://github.com/citysciencelab/open-city-toolkit/wiki/Open-City-Toolkit-%E2%80%90-User-manual#23-selection). After drawing the polygon is completed, the measurement of the area (in square kilometer and square miles) and the perimeter (in kilometers and miles) is displayed.   






### 5 Workshops with the Open City Toolkit

In order to make urban development processes more comprehensible, predictable and interactive, GIZ & HCU have developed this scalable, mobile and low-cost tool based on multi-touch table technology. The interactive technology can be used to visualise and analyse complex urban data, jointly among local practitioners and/or with citizens. It can complement "traditional" forms of public participation as well as purely internet-based forms of participation, or support multi-stakeholder decision-making. Thus, the quality and effectiveness of consultation and participation of both public and institutional stakeholders increases, fostering more transparent and evidence-based planning and driving digitalisation in different sectors of local city governments. Furthermore, it helps public administrations to overcome the sectoral divide by sharing spatial data in an easy and comprehensive way.

Digitization offers great potential to facilitate participatory, more transparent planning and evidence-based decision making. However, existing digital solutions fail to bring stakeholders together and to enable real dialogue due to their purely virtual nature (i.e. online-based platforms). Furthermore, quantitative (e.g. statistical) data often is too complex and abstract for decision-makers and citizens to comprehend - let alone to work with.

Resulting from this are two major use cases for the application of the open city toolkit:

* **The use in expert discussions to support decision-making:** Using, and interacting with complex urban data such as legal planning frameworks, planning information, or infrastructural systems, without necessarily having expertise in Geographic Information Systems (GIS)

*  **The use in multi-stakeholder participation workshops:** 
Effectively involving the broad citizenship into urban development planning projects in order to address their needs and ensure their engagement and participation in the decision-making and acceptance-finding processes.

The following chapter summarises lessons on how to use the OpenCityToolkit for the above mentioned use cases. These lessons are mainly drawn from three projects that the CityScienceLab at HafenCity University has implemented in cooperation with different departments in the city of Hamburg: DIPAS (Digital Participation System), COSI (Cockpit for Social Infrastructure) and FindingPlaces. While the DIPAS project is the implementation of an integrated digital participation system for informal citizen participation in planning, that can be used online and on-site, the COSI project focuses on creating a digital planning support tool to provide city planners with a range of analysis functions as basis for decision-making and discussion and is hence, meant for experts. The FindingPlaces project organised numerous workshops with citizens to identify public areas for building refugee accommodation. Besides encouraging a city-wide dialogue on how and where to find accommodation for a large group of refugees arriving in Hamburg, it showcased the complexity of planning processes and thus helped develop an increased acceptance within civil society.

These lessons also built on experiences with a first prototype of the Open City Toolkit that was used in workshops with local stakeholders in India and Ukraine. 

Advantages of using tools such as the OpenCityToolkit in expert discussions:

* Allow inter-disciplinary use within different specialist authorities and district offices and hence, encourages dialogue and cooperation between different experts/departments.
* Data integration through cross-layering or overlaying information allows for different kinds of analyses.
* Social planners or planners without GIS expertise can also conduct their own analyses due to the simplified nature of such tools.
* Applications are not limited to urban planning, but can be multiple, such as health, social services, real estate, etc.
* They simplify analytical tasks, visualize connected data in a readable and tangible way and can be tailored to reflect the actual workflow of planners.
* They enable users to access data and /or models to make better decisions, thus leaving the human user as the one ultimately drawing conclusions.

Advantages of using tools such as the OpenCityToolkit for multi-stakeholder participation:

* Facilitates direct discussion between experts and non-experts leading to evidence-based and goal-oriented interaction. 
* The dialogue between citizens can be rationalized by shifting from a theoretical discussion to a more tangible level through clear visualization of facts thus providing a reality check.
* Incorrect/vague information can immediately be replaced by evidence-based data on specific locations. Participants can help bridge a data availability gap by providing their valuable local knowledge of the city and area in question. This could result in complementing already available data.
* Can enhance the ’soft’ level of human interaction, making citizens feel like partners in decisions that affect their lives.
* Can contribute to political literacy of the general citizenship.

Possible disadvantages of using tools such as the OpenCityToolkit for the two described use cases:

* The success of such workshops is highly dependent on the local moderation teams and how they conduct the workshop, explaining the use of the table and inviting participants. For example, the positioning of the moderator influences distribution of participants at the table. 
* Each workshop requires heavy adaptation to the number and characteristics of the participants and the nature of the event.
* Tight schedules can result in insufficient time to carry out an effective round of workshop.
* The size of the touch-table limits the number of participants and can contribute to a selection bias.
* Non-experts might have problems understanding professional planning content, e.g. if they are not used to working with maps and satellite images.
* Lack of available urban data can lead to insufficient, inaccurate or asymmetric results.
* Pre-processing of data can allow for manipulation of the overall process outcome.
* Legal considerations and transparency laws should be considered, e.g. in terms of access to data.

Concrete lessons for organizing multi-stakeholder participation workshops with tools such as the OpenCityToolkit:

* The workshop should be adapted to (a) the type of openness of the event (participation with or without registration has an influence on the involvement in the workshop), (b) the content and depth of the event (brainstorming or in-depth concept), (c) the format (information event, workshop), (d) the number and characteristics of participants. 
* Interaction works well if the table is integrated into the workshop process, e.g. with a specific task/narrative and time during the workshop programme. Setting clear goals for the table use is thus of high importance.
* It is important to make sure that participants perceive the table and understand that they are invited to take part, even without actively asking for information, e.g. spatially/visually - for example by means of posters or movable walls. 
* The location of the table within the room is decisive for interaction and to increase access.
* The moderator should actively help participants to distribute evenly and e.g. to create a second row.
* There can be a feeling of being excluded in the north of the map. It should be considered to leave this side free, or position the moderator there. 
* There is a need to address different personalities, e.g. the moderator can encourage quieter participants to make sure their voices are also heard, and not only focus on those that are the loudest or most active ones. 
* Moderation and workshop programme need to be adapted depending on participants’ age and experience with digital media.
* If there is no moderator, which can also be an option, the purpose and central functionalities need to be explained in writing, either on a poster next to the table or by the system itself, thus inviting participants to become acquainted with the system autonomously.
* There needs to be a balancing between the time used to understand how the tool works and the actual content discussion. Consider to only have a limited number of people operate the tool (with prior instructions and familiarisation). 
* Importance to reduce participant’s potential perception that control of technology and analyses are in the hands of the tool developers.
* Exit-surveys and post-workshop meetings are important for a feedback loop.
* Team capacities for conducting such workshops are 4-8 people: a combination of relevant authorities, moderator, scientific researcher and tech support.
* It should be transparent for all participants how their inputs and contributions are used in the participatory process. What effect they might have and what decisions/questions are outside of the participatory process. 
* All results produced in the workshops shall be aptly communicated to participants in / after workshops and be made accessible.

Example workshop choreography:

1. Introduction of the tool and role of its use in the workshop
2. Tutored test play to familiarise with the system
3. Focus issue: Jointly working on a specific task
4. Participants independently search and analyse (according to instructions/guidelines)


























 


