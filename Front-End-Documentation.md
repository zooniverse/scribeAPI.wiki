# Front-End Documentation

## Terms/Keywords
###subject 
A uniquely identifiable media document, usually containing an image, that users are asked to work on; contained in a JSON object along with data that includes a URI, classification count (see _classification_), and any parent subjects. 

Depending on the workflow, subjects may generate child subjects with their own workflow. A typical example is as follows: Users may annotate a primary subject by placing marks on regions that require subsequent transcription. Once a mark is submitted, it becomes a child subject with its own workflow. In this case, the secondary workflow could be a series of transcription tasks. In theory, the child subjects can continue to generate additional child subjects _ad infinitum_, but keep in mind that the initial goal can take exponentially longer to complete.

* **primary** The initial subject that users are asked to work on; by default belongs to the Mark workflow
* **secondary** Immediate descendant of the primary subject; by default belongs to the Transcribe workflow
* **tertiary** Immediate descendant of the secondary subject; grandchild of the primary subject; by default belongs to the Verify workflow.
* **k-ary** Additional descendants (quartenary, etc.) of the primary subjects; while, supported, their use is strongly discouraged unless a custom project demands it.

### classification 
A record of a volunteer’s responses to a given subject’s workflow; contains the subject id and annotation

### annotation
A record of the user's response to a given task; for example, a _mark_ that designates a region to be transcribed, the answer to a question, in the Mark and Transcribe workflows, respectively. 

### workflow 
Represents the series of marking, transcribing, or verification tasks, both ordered and unordered, for a set of subjects; there is a one-to-one correspondence between a subject and a workflow 

mark workflow: 
transcribe workflow: 
verify workflow
task
tbd: one general task component which is passed tools or several specific tasks that are pre-populated with tools?
tools:  interface components that allow a volunteer to execute a given task