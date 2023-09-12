### Module Query Area


### Module Cotopaxi eruption scenarios
Description: when upload the lahar flow risk zone gpkg layer



![System error when upload lahar flow layer](https://github.com/digitalcityscience/TOSCA/assets/141017936/0ed39ece-a70f-4c40-81ee-8545f5a4acbf)


### 90N Error
Description: only occur when install TOSCA on windows machine, this error happens "set basemap" or "set selection"<br />
set basemap docker log:<br />
tosca-webapp-1     | Executing <v.in.ogr -o input=/oct/data_from_browser/map.osm layer=points output=points_osm --overwrite> ...<br />
tosca-webapp-1     | ERROR: Invalid north field: 90N<br />
<br />

![Error when set basemap or selection on windows](https://github.com/digitalcityscience/TOSCA/assets/141017936/fda32a22-6c9d-48fe-8ec7-5d0eb968a97f)

set selection docker log:<br />
tosca-webapp-1     | Executing <v.import input=/oct/data_from_browser/drawing.geojson output=selection --overwrite> ...<br />
tosca-webapp-1     | ERROR: Invalid north field: 90N<br />
tosca-webapp-1     | Traceback (most recent call last):<br />
tosca-webapp-1     |   File "/usr/lib/grass76/scripts/v.import", line 291, in <module><br />
tosca-webapp-1     |     sys.exit(main())<br />
tosca-webapp-1     |   File "/usr/lib/grass76/scripts/v.import", line 188, in main<br />
tosca-webapp-1     |     if grass.parse_command('g.proj', flags='g')['name'] == 'xy_location_unprojected':<br />
tosca-webapp-1     |   File "/usr/lib/grass76/etc/python/grass/script/core.py", line 518, in parse_command<br />
tosca-webapp-1     |     res = read_command(*args, **kwargs)<br />
tosca-webapp-1     |   File "/usr/lib/grass76/etc/python/grass/script/core.py", line 478, in read_command<br />
tosca-webapp-1     |     return handle_errors(returncode, stdout, args, kwargs)<br />
tosca-webapp-1     |   File "/usr/lib/grass76/etc/python/grass/script/core.py", line 334, in handle_errors<br />
tosca-webapp-1     |     returncode=returncode)<br />
tosca-webapp-1     | grass.exceptions.CalledModuleError: Module run None ['g.proj', '-g'] ended with error<br />
tosca-webapp-1     | Process ended with non-zero return code 1. See errors in the (error) output.<br />