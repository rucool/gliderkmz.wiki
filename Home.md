# RU‐COOL glider track .kmz generation

The main script [gliderkmz.py](https://github.com/rucool/gliderkmz/blob/master/gliderkmz.py) in this repository uses Jinja [templates](https://github.com/rucool/gliderkmz/tree/master/templates) to generate .kmz files of glider tracks. This python script can take a specific deployment name (format: glidername-YYYYMMDDTHHMM) OR "active" as the main argument. For example:

    > python ./gliderkmz.py ru34-20240301T1336 -t templates -st sensor_thresholds.yml -s savedir

Generates a .kmz file for ru34-20240301T1336 with the default input "-kml_type deployed", which is the default glider track with pop-ups for all surfacings containing pertinent information parsed from the surface dialog files that are accessed via the [RU-COOL glider API](https://marine.rutgers.edu/cool/data/gliders/api/).

Other options for -kml_type:
* deployed_ts: same as "deployed" with the option to filter the glider track by time
* deployed_uv: same as "deployed" with vectors at each glider surfacing that depict the final location of the glider if drifting for 24-hours (an indication of strength and direction of depth-averaged currents)
* deployed_uv_ts: combination of "deployed_ts" and "deployed_uv"

Alternatively, a .kmz file containing all active glider deployments, determined by querying the [Active Deployments API](https://marine.rutgers.edu/cool/data/gliders/api/deployments/?active), can be generated using the following command:

    > python ./gliderkmz.py active -t templates -st sensor_thresholds.yml -s savedir


Additional required arguments for the script are:

* location of the [.kml templates](https://github.com/rucool/gliderkmz/tree/master/templates)
* location of the sensor_thresholds.yml [config file](https://github.com/rucool/gliderkmz/tree/master/configs)
* save directory

There are example [shell scripts](https://github.com/rucool/gliderkmz/tree/master/shell) that illustrate how to run the gliderkmz.py script for [active deployments](https://github.com/rucool/gliderkmz/blob/master/shell/active_kmz.sh) and [individual deployments](https://github.com/rucool/gliderkmz/blob/master/shell/deployment_kmz.sh).
