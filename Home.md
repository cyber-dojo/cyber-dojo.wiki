Work-In-Queue, by repository, in no particular order.

# creator 
- rework so home page has two buttons; [create a new practice] and [join an existing practice] (medium size)
  - after choosing LTF and exercise, you are presented with three creation choices...
    - Solo Style: I'm working on my own
    - Ensemble Style: We'll practice together, all taking turns on the same files
    - Classroom Style: We'll practice separately, each using our own files.


# web
- upgrade to the latest CodeMirror (large)
- use white traffic-light for the opening files, and always show red/amber/green predict checkboxes when prediction is on (medium)

# saver
- migrate katas held in v0 format to v2 format (large)
- migrate katas held in v1 format to v2 format (large)
- extend the API to receive micro-events. Eg, file new/rename/delete, change of current file (large)

# differ
- move Merkely reporter cronjob into a new repo called merkely-reporter (small)
- move diff for v2 kata into saver for speed increase (v2 stores in git format) (large)

# dashboard
- fix refresh so animal avatar icons on the left are always in view (?)

# runner
- move traffic-light colour calculation from a Ruby lambda (inside the docker image) to a Javascript function (running in the browser) which is a visible/editable file, like cyber-dojo.sh. Need care with this; the Javascript could be badly formed, can you do an 'eval' in Javascript and catch the exceptions like the Ruby wrapper inside runner does? (v.large)

# languages-start-points
- upgrade language-test-framework images that are failing the latest-release test (small but lots of them)
- add version number of language compiler/interpreter to display_name in all manifest.json files (small but lots of them)

# commander
- create separate utility to create a start-point image?
- aim to move to minikube cluster to run a local server and drop commander?



