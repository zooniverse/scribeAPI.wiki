## Load a new project:

To load a project called “proj-name” with configuration path [ROOT]/project/proj-name:
```
  project:load[proj-name]
```

Project:load is always non-destructive. Calling project:load on a project that has already been loaded will update the content, style, subjects, and workflows of the project without destroying anything. Primary keys will persist as will classifications and generated subjects. Any new subjects found in the subjects jsons will be added. If the database contains subjects not found in the subjects jsons, those subjects will be marked 'inactive' but not deleted.

## Update a specific area of a project:

For speed, one may wish to skip certain aspects of project load. To only update a specific area of a project, pass the optional AREA param to `project:load`:

```
  project:load[proj-name,AREA]
```

AREA can be any of the following:
* `content`: Update page content, help texts (excluding help text occurring inside workflow jsons), & tutorials
* `style`: Update custom images, js, fonts, and styles
* `subjects`: Update groups, sets, subjects (without deleting anything)
* `workflows`: Update workflows & tasks

For example, to activate changes one has made to styles.css, custom.js, or changes to fonts:
```
  project:load[proj-name,style]
```

To activate changes made to a Mark task (or anything else task related):
```
  project:load[proj-name,workflows]
```

After adding several new subjects csvs, to activate the new subjects (without deleting any existing):
```
  project:load[proj-name,subjects]
```

## Delete a project:

To clear the database of all projects, subjects, and classifications:

```
  project:drop[proj-name]
```

Note that, unless the database contains another project, this will completely break the app. This should only be used to remove a project from the database that one no longer needs.

## Drop-reload a project

To drop a project (including all classifications and subjects) and completely rebuild it in one call, use the following:

```
  project:reload[proj-name]
```

----

Next step: [[Setting up OAuth & Deploying]]