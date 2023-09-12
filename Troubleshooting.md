### Module Query Area


### Module Cotopaxi eruption scenarios
Description: when upload the lahar flow risk zone gpkg layer



![System error when upload lahar flow layer](https://github.com/digitalcityscience/TOSCA/assets/141017936/0ed39ece-a70f-4c40-81ee-8545f5a4acbf)


### 90N Error
Description: only occur when install TOSCA on windows machine, this error happens "set basemap" or "set selection"<br />
docker log:<br />
tosca-webapp-1     | Executing <v.in.ogr -o input=/oct/data_from_browser/map.osm layer=points output=points_osm --overwrite> ...<br />
tosca-webapp-1     | ERROR: Invalid north field: 90N<br />
<br />
![Error when set basemap or selection on windows](https://github.com/digitalcityscience/TOSCA/assets/141017936/fda32a22-6c9d-48fe-8ec7-5d0eb968a97f)
