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