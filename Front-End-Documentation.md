# Front-End Documentation

## Terms/Keywords
###subject 
A uniquely identifiable media document, usually containing an image, that users are asked to work on; contained in a JSON object along with data that includes a URI, classification count (see _classification_), and any parent subjects. 

Depending on the workflow, subjects may generate child subjects with their own workflow. A typical example is as follows: Users may annotate a primary subject by placing marks on regions that require subsequent transcription. Once a mark is submitted, it becomes a child subject with its own workflow. In this case, the secondary workflow could be a series of transcription tasks. In theory, the child subjects can continue to generate additional child subjects _ad infinitum_, but keep in mind that the initial goal can take exponentially longer to complete.

* **primary** The initial subject that users are asked to work on.
* **secondary**, **k-ary** Sections, as marked by volunteers, of a primary media document to be transcribed. A secondary subject always maintains its parent objectID
secondary subjects and have secondary subjects. For example a mark task on a primary subject can create a transcription subject which after being transcribed 5 times can produce a consensus subject. Primary-> Transcribe -> Verify
classification: a record of a volunteer’s responses to a given subject’s workflow; contains the subject id and annotations
annotation: a record of the event data associated with a volunteer’s response, for example in the transcribe phase on notes from nature this would be the answer to one of the input prompts for a label.
workflow: represents the series of marking or transcribing tasks, both ordered and unordered, for a set of subjects. 
mark workflow: 
transcribe workflow: 
verify workflow
task
tbd: one general task component which is passed tools or several specific tasks that are pre-populated with tools?
tools:  interface components that allow a volunteer to execute a given task