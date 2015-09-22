# Setting up your project

If you follow along step-by-step, there's a very good chance you'll create your first Scribe project. Since each project has its own combination features and requirements, there may be sections that you can skip. Rest assured, we will tell you when you can do so.

## Set up your environment

With the exception of the Mongo database and node modules, the setup of a Scribe project is more or less like a typical Rails project.

- [Mac OSX Setup](Setup-Mac-OSX)
- [Windows Setup](Setup-in-Windows-Vagrant)
- [Unix Setup](Setup-Unix)

## Configure your project

Typically, the only thing you'll need to do after preparing your images and setting up your environment is to create the configuration file to suit your project's needs.

### Create your project directory and files

1. In the `project/` directory, create a new folder with your project name, e.g. `my_project`
2. This new folder should have the following file structure:
   ```
   my_project/
   +-- content/
   |   +-- help/
   +-- images/
   +-- subjects/
   +-- tutorial/
   +-- workflows/
   +-- custom.js
   +-- project.json
   +-- styles.css
   ```

3. Take a look at example files in the project directories: [anzac](https://github.com/zooniverse/scribeAPI/tree/master/project/anzac), [emigrant](https://github.com/zooniverse/scribeAPI/tree/master/project/emigrant), or [whale_tales](https://github.com/zooniverse/scribeAPI/tree/master/project/whale_tales). You can even copy one of these projects, then add/remove/modify the files as necessary

We will go into more detail about what goes into these files and folders in the next steps.

### Enter Project Details

Create a file `project.json` in your project directory like so:

```
my_project/
+-- images/
|   +-- logo.svg
|   +-- background.jpg
+-- project.json
```

And fill in the following JSON

```json
{
  "title": "My Project: The One About Cats",
  "short_title": "My Project",
  "summary": "We want to see if (yes obviously) cats are better than animals",
  "logo": "/assets/my_project/logo.svg",
  "background": "/assets/my_project/background.jpg",
  "admin_email": "admin@myproject.org",
  "team_emails": [
    "cat@myproject.org",
    "kitten@myproject.org"
  ],

  "team": [
    {
      "name": "Simba",
      "role": "Lion",
      "image": "http://placekitten.com/200/300",
      "organization": "businesscat"
    },
    {
      "name": "Butch Catsidy",
      "role": "Cat",
      "image": "http://placekitten.com/200/300",
      "organization": "businesscat"
    }
  ],

  "organizations": [
    {
     "title": "Business Cat",
     "description": "Deficit? You've got to be kitten me",
     "url":"http://businesscat.org",
     "logo": "http://businesscat.org/logo.png"
    }
  ],

  "forum": {
    "type": "discourse",
    "base_url": "http://catchat.biz"
  }

}
```

### Create your project workflows

A workflow represents the series of marking, transcribing, or verification tasks, both ordered and unordered, for a set of subjects (e.g. documents, images). There is a one-to-one correspondence between a subject and a workflow. A project's workflows are defined in the following files:

```
my_project/
+-- workflows/
|   +-- mark.json
|   +-- transcribe.json
|   +-- verify.json
```

#### Mark workflow

The `mark.json` workflow requires users to annotate the location of specific fields or to simply answer questions about specific fields, for example whether or not a field is present in the document. If your project does not require transcription or validation, this is the only workflow you need.

You can see sample configurations in our sample projects: [anzac](https://github.com/zooniverse/scribeAPI/blob/master/project/anzac/workflows/mark.json), [emigrant](https://github.com/zooniverse/scribeAPI/blob/master/project/emigrant/workflows/mark.json), and [whale_tales](https://github.com/zooniverse/scribeAPI/blob/master/project/whale_tales/workflows/mark.json).

##### Marking tasks

A Mark workflow consists of one or more tasks for the user to perform on a document. In this example, we will create three ordered tasks that will be queued up for the next transcribe task.

```
{
  "name":"mark",
  "label":"Mark Workflow",
  "generates_subjects": true,
  "generates_subjects_for": "transcribe",
  "first_task":"the_first_task",
  "tasks": {
    "the_first_task": {
      "next_task": "the_second_task"
    },
    "the_second_task": {
      "next_task": "the_last_task"
    },
    "the_last_task": {
      "next_task": null
    }
  }
}
```

##### Core tools

Certain tools (e.g. 'pickOne') are "core tools", meaning they can appear in any workflow. 

```
...
    "the_first_task": {
      "tool": "pickOne",
      "next_task": "the_second_task"
    },
...
```

Here is the list of tools available for the marking task:

- `pickOne` - user selects one option from a list of options, similar to a radio button
- `pickOneMarkOne` - 
- `pickMany`
- `SingleChoiceTask`

##### Marking Tools

Each marking task will have a tool associated with it. This will define what the user will be asked to do.

----

Here are some descriptions of the mark workflow parameters:

| PARAMETER | TYPE | DEFAULT VALUE | REQUIRED? | DESCRIPTION |
| :-------- | :--- | :------------ | :-------- | :---------- |
| `tool` | String, tool [pick_one, point, row, rectangle, text, select, number, date] | pick_one | yes | The tool used to perform this task, see [tools reference](#tools) for details |
| `field_name` | String, key | none | yes | The name of the data-model field, e.g. "date" |
| `label` | String | none | yes | The human-readable name of this task, e.g. "Date" |
| `instruction` | String | none | no | Descriptive text for this task, e.g "Please type-in the date" |
| `next_task` | String, key | nil | no | The key of the task that follows this one |

#### Example task objects

```javascript
var transcribe_tasks = {
  journal_date: {
    key: 0,
    tool: 'singleDate',
    field_name: 'date',
    label: 'Date',
    instruction: 'Please type-in the log date.',
    next_task: 'journal_entry'
  },
  journal_entry: {
    key: 1,
    tool: 'textBlock',
    field_name: 'journal_entry',
    label: 'Journal Entry',
    instruction: 'Please type-in the journal entry for this day.',
    next_task: 'additional_comment'
  },
    additional_comment: {
    key: 2,
    type: 'textBlock',
    field_name: 'other_entry',
    label: 'Other Entry',
    instruction: 'Type something, anything.',
    next_task: nil
  }
};
```

### Define workflows

You can create a new workflow by creating an object with the following parameters:

| PARAMETER | TYPE | DEFAULT VALUE | REQUIRED? | DESCRIPTION |
| :-------- | :--- | :------------ | :-------- | :---------- |
| `name` | String | none | yes | The name of this workflow, e.g. "transcribe" |
| `label` | String | none | yes | The human-readable name of this workflow, e.g. "Transcribe Workflow" |
| `first_task` | String, key | none | yes | The key of the first task, e.g. "journal_entry" |
| `tasks` | Hash of Objects, tasks | none | yes | A hash of task objects |
| `enables_workflows` | Hash of Objects, workflows | none | no | A hash of workflow objects that this workflow enables |
| `project` | Object, project | none | yes | The project to which this workflow belongs |

#### Example workflow object

```javascript
var transcribe_workflow = Workflow.create(
  {
    name: 'transcribe',
    label: 'Transcribe Workflow',
    first_task: 'journal_entry',
    tasks: transcribe_tasks,
    enables_workflows: {},
    project: project
  }
);
```

### Define assets path

You can configure where your assets are being pulled from by...

### <a name="tools"></a>Tools reference

Here is a list of interface tools available for users to perform tasks with. You can refer to this table when defining your tasks.

#### Core Tools

Core tools can appear in either the Transcribe and Mark workflows

##### Pick One

A simple tool that presents two or more optional tasks. Contains parameter `options`, an array of hashes with following properties:

| PARAMETER | TYPE | DESCRIPTION |
| :-------- | :--- | :------------ |
| `label` | String, pixels | Friendly label of option |
| `task` | String, key | Key of TASK to jump to if user clicks this option |

#### Marking Tools

##### Point Tool

A single point [x, y] in an image. Options:

| PARAMETER | TYPE | DEFAULT VALUE |
| :-------- | :--- | :------------ |
| `radius` | Integer, pixels | 40 |
| `fill_color` | String, CSS color | rgba(0,0,0,0.30) |

##### Text Row Tool

Document-wide rectangular selector suited to identifying rows of horizontal text that span the width of the document. Options:

| PARAMETER | TYPE | DEFAULT VALUE |
| :-------- | :--- | :------------ |
| `fill_color` | String, CSS color | rgba(0,0,0,0.30) |
| `stroke_color` | String, CSS color | #fff |
| `stroke_width` | Integer, pixels | 3 |
| `min_height` | Integer, pixels | 0 |
| `max_height` | Integer, pixels | none |

##### Rectangle Tool

A single rectangular region [x, y, w, h] in an image. Same options as Text Row Tool, plus:

| PARAMETER | TYPE | DEFAULT VALUE |
| :-------- | :--- | :------------ |
| `min_width` | Integer, pixels | 0 |
| `max_width` | Integer, pixels | none |

#### Transcribing Tools

##### Text Tool

A single text input. Options:

| PARAMETER | TYPE | DEFAULT VALUE | DESCRIPTION |
| :-------- | :--- | :------------ | :---------- |
| `limit` | Integer | none | Character limit |
| `suggest` | Array of Strings or URL String | [] | auto-complete suggestions for current entry |
| `multiline` | Boolean | false | Indicates whether or not value is expected to have line-breaks. |
| `match` | String | none | Regex defining valid strings (e.g. "^[a-z]+$") |

##### Number Tool

An extension of the Text Tool. Options:

| PARAMETER | TYPE | DEFAULT VALUE |
| :-------- | :--- | :------------ |
| `minimum` | Integer or Float | none |
| `maximum` | Integer or Float | none |

##### Select Tool

Useful when expected values are few, presents valid options as a list, optionally with a manual entry. Options:

| PARAMETER | TYPE | DEFAULT VALUE | DESCRIPTION |
| :-------- | :--- | :------------ | :---------- |
| `options` | Array of Strings | [] | The options to select from |
| `allow_other` | Boolean | false | If true, final option will be "Other..." and will allow manual entry |
| `multiselect` | Boolean | false | If true, multiple values can be selected |

##### Date Tool

A date (and date range) picker that supports approximates dates and pre-1970 dates. Options:

| PARAMETER | TYPE | DEFAULT VALUE | DESCRIPTION |
| :-------- | :--- | :------------ | :---------- |
| `minimum` | String, date | none | ISO 8601 date string establishing oldest allowed date (e.g. "-30000101" for 3000 BCE) |
| `maximum` | String, date | none | ISO 8601 date string establishing maximum allowed date (e.g. "20150227") |
| `range` | Boolean | false | If true, a date range may be selected |
| `allow_approximate` | Boolean | false | If true, user may check a box to indicate date is approximate. |

## Customize your project

### Add custom pages

You can add custom pages directly in your configuration file. Simply create an array of page objects with the following parameters:

| PARAMETER | TYPE | DESCRIPTION |
| :-------- | :--- | :---------- |
| `name` | String | The name of the page as it appears in the URL, e.g. "about" |
| `title` | String | The human-readable title of the page, e.g. "About Us" |
| `content` | String, html | The content of the page in HTML |

#### Example page objects

```javascript
var pages = [
  {
    name: 'science',
    title: 'Science Page',
    content: '<h1>Science Page</h1><p>I am a science!</p>'
  },{
    name: 'about',
    title: 'About Us',
    content: '<h1>About Us</h1><p>This is the about page.</p>'
  }
]
```

### Change the look and feel

You can override the default look-and-feel by...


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

