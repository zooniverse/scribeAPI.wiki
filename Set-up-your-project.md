# Setting up your project

If you follow along step-by-step, there's a very good chance you'll create your first Scribe project. Since each project has its own combination features and requirements, there may be sections that you can skip. Rest assured, we will tell you when you can do so.

## Set up your environment

Scribe requires Rails, MongoDB, and Node to be installed. Select your operating system for step-by-step instructions:

- [Mac OSX Setup](Setup-Mac-OSX)
- [Windows Setup](Setup-in-Windows-Vagrant)
- [Unix Setup](Setup-Unix)

## Configure your project

1. [Creating Your Project](Creating-Your-Project) - Input information about your project
2. [Define Your Project Workflows](Project-Workflows) - Define what you are asking your users to do
3. [Define Your Project Subjects](Project-Subjects) - Define what documents or images you are asking your users to perform tasks on
4. [Create Help Content](Project-Help-Content) - _(optional)_ Create tips and tutorials to help your users perform tasks
5. [Customize Design](Project-Design-Customization) - _(optional)_ Adjust the look and feel of your project

## Launch your project


# Rake Project Commands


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

