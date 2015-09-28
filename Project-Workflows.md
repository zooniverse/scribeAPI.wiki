A workflow represents the series of marking, transcribing, or verification tasks, both ordered and unordered, for a set of subjects (e.g. documents, images). There is a one-to-one correspondence between a subject and a workflow. A project's workflows are defined in the following files:

```
my_project/
+-- workflows/
|   +-- mark.json
|   +-- transcribe.json
|   +-- verify.json
```

* **Mark workflows** asks users to annotate the location of specific fields or to simply answer questions about specific fields, for example whether or not a field is present in the document. If your project does not require transcription or validation, this is the only workflow you need.
* **Transcribe workflows** asks users to transcribe the text on the document for a particular field, annotated during the mark task workflow.
* **Verify workflows** asks users to compare two or more transcriptions of the same field and select the most accurate. This workflow is not required if you trust the accuracy of the annotations generated in the previous steps.

A basic workflow.json file might look like this:

```javascript
{
  "name":"mark",
  "label":"Mark Workflow",
  "retire_limit": 3,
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

All workflows support the following properties:

* `name`: _String_ - Unique key for this workflow. Must be one of 'mark', 'transcribe', or 'verify'
* `label`: _String_ - Friendly name for workflow
* `retire_limit`: _Int_ - Number indicating threshold for retiring the subject operated on in a given workflow. Mostly relevant to Mark workflow, where `retire_limit` is the number of times we require someone to say "There is nothing left to mark." In the Transcription & Verification workflows, `retire_limit` is ignored in favor of `subject_generation_after`. **Default `3`**.
* `generates_subjects`: _Bool_ - Indicates that some submitted classifications may generate secondary/tertiary subjects. **Default `true`**.
* `generates_subjects_for`: _String_ - Name of next workflow (if any) to associate with generated subjects, e.g. 'transcribe','verify', or null, which indicates there is no next workflow. **Default `null`**.
* `generates_subjects_after`: _Int_ - Number of classifications a generated subject must represent before it's activated for the next workflow. In Transcribe and Verify workflow, upon activating a generated subject, the parent subject acquires status "complete". **Default `1`**.
* `generates_subjects_max`: _Int_ - Max number of distinct annotations that a generated subject may represent before we mark its status 'contentious'. **Default `10`**.
* `generates_subjects_method`: _String_ - Available options are:
  * `one-per-classification`: **(default)** Indicates that the submitted classification's annotation should be used to generate a single subject without considering any other classifications submitted for that subject. Used in Mark when generating subjects for Transcribe.
  * `collect-unique`: Indicates that the generated subject should assemble all distinct classifications for the given subject as a list. Used in Transcribe when generating subjects for Verify.
  * `select-most-popular`: Indicates that the generated subject should consider all classifications for the given subject and select the annotation value that is most popular. Used in Verify for generating
* `first_task`: TASK key of first task to invoke.
* `tasks`: Hash mapping task keys to TASKs

You can see sample configurations in our sample projects: [anzac](https://github.com/zooniverse/scribeAPI/blob/master/project/anzac/workflows), [emigrant](https://github.com/zooniverse/scribeAPI/blob/master/project/emigrant/workflows), and [whale_tales](https://github.com/zooniverse/scribeAPI/blob/master/project/whale_tales/workflows).

## Tasks

A task is an action your ask a user to perform on a subject. A workflow has one or more tasks that can be ordered or unordered. Here is an example of a typical task:

```javascript
  tasks: {
    "determine_has_records": {
      "tool": "pickOne",
      "tool_config": {
        "options": {
          "yes": {
            "label": "Yes",
            "next_task": "identify_records"
          },
          "no": {
            "label": "No"
          }
        }
      }
    },
    "identify_records": {
      ...
    }
  }
```

A task supports the following properties

* `key`: _String_ - Workflow-unique alphanumeric (e.g. '0','1','mark_one'). Established as key of the task in the tasks hash in the workflow.json.
* `tool`: _Enum_ - One of "pickAndMarkOne", "pointTool", "rectangleTool", "pickOne", "textTool", "numberTool", "dateTool", "compositeTool", "verifyTool". See below for detailed descriptions of these tools.
* `instruction`: _Text_ - Friendly prompt given to user, which contextualizes task (e.g. "How many penguins are there?", "What color is this penguin?", "Choose the type of document")
* `help`: _Hash_ - Help text can be constructed in one of two ways:
  * As a markdown file. For example, this configuration looks for the file `identify_records.md` in the `/project/my-project/content/help` folder:
    
    ```javascript
    "help": {
      "file": "identify_records"
    },
    ```
    
  * As a hash in the following format:

    ```javascript
    "help": {
      "title": "How To Identify Records",
      "body": "Typically records have a unique ID on the top right-hand side of the document"
    }
    ```
    
* `generates_subjects`: _Bool_ - Indicates that some submitted classifications may generate secondary/tertiary subjects.
* `generates_subject_type`: _String_ - Unique string identifying the type of subject generated. This must be unique across all tasks in the workflow. The value must match a task key in the destination workflow.
* `tool_config`: _Hash_ - Specify arbitrary tool options. See the section on Tools below.

## Tools

### Core tools

Certain tools (e.g. 'pickOne') are "core tools", meaning they can appear in any workflow. 

```javascript
    "the_first_task": {
      "tool": "pickOne",
      "next_task": "the_second_task"
    },
```

Here is the list of tools available for the marking task:

- `pickOne` - user selects one option from a list of options, similar to a radio button
- `pickOneMarkOne` - 
- `pickMany`
- `SingleChoiceTask`

### Marking Tools

Each marking task will have a tool associated with it. This will define what the user will be asked to do.