Work-In-Queue, by repository, in no particular order, with a size indication.

# creator 
- rework so home page has two buttons; [create a new practice] and [join an existing practice]. Medium 
  - after choosing LTF and exercise, you are presented with three creation choices...
    - Solo Style: I'm working on my own
    - Ensemble Style: We'll practice together, all taking turns on the same files
    - Classroom Style: We'll practice separately, each using our own files.
    - Started on branch `create-type-last`

# web
- upgrade to the latest CodeMirror. Large
- use white traffic-light for the opening files, and always show red/amber/green predict checkboxes when prediction is on. Medium
- instead of [output] tab have [stdout,stderr,status=1] tab with stdout in blue (if present), stderr in red (if present). Small.
- allow some files (eg test files) to be marked read-only. Large.
- provide env-var to disable prediction+auto_revert. Small.
- extend diff to show micro-events. Eg, file new/rename/delete, change of current file. Medium

# saver
- migrate katas held in v0 format to v2 format. Large
- migrate katas held in v1 format to v2 format. Large
- extend the API to receive micro-events. Eg, file new/rename/delete, change of current file. Medium

# differ
- move diff for v2 kata into saver for speed increase (v2 stores in git format). Large

# dashboard
- fix refresh so animal avatar icons on the left are always in view. Size=?
- allow multiple groups on a single dashboard (tabs?). Medium.

# runner + web
- move traffic-light colour calculation from a Ruby lambda (inside the docker image) to a Javascript function (running in the browser) which is a visible/editable file, like cyber-dojo.sh. Need care with this; the Javascript could be badly formed, can you do an 'eval' in Javascript and catch the exceptions like the Ruby wrapper inside runner does? Very Large

# languages-start-points
- upgrade language-test-framework images that are failing the latest-release test. Small, but lots of them
- add version number of language compiler/interpreter to display_name in all manifest.json files. Small, but lots of them

# commander
- create separate utility to create a start-point image?
- aim to move to minikube cluster to run a local server and drop commander?



