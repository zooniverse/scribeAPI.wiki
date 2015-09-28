A subject is uniquely identifiable media document, usually containing an image, that users are asked to work on. There are up to three types of subjects in a typical project:

* **primary** The initial subject that users are asked to work on; by default belongs to the Mark workflow.
* **secondary** Immediate descendant of the primary subject; by default belongs to the Transcribe workflow.
* **tertiary** Immediate descendant of the secondary subject; grandchild of the primary subject; by default belongs to the Verify workflow.

Depending on the workflow, subjects may generate child subjects with their own workflow. A typical example is as follows: Users may annotate a primary subject by placing marks on regions that require subsequent transcription. Once a mark is submitted, it becomes a child subject with its own workflow. In this case, the secondary workflow could be a series of transcription tasks. In theory, the child subjects can continue to generate additional child subjects ad infinitum, but keep in mind that the initial goal can take exponentially longer to complete.

## Setting up your primary subjects




