A subject is uniquely identifiable media document, usually containing an image, that users are asked to work on. There are up to three types of subjects in a typical project:

* **primary** The initial subject that users are asked to work on; by default belongs to the Mark workflow.
* **secondary** Immediate descendant of the primary subject; by default belongs to the Transcribe workflow.
* **tertiary** Immediate descendant of the secondary subject; grandchild of the primary subject; by default belongs to the Verify workflow.

Depending on the workflow, subjects may generate child subjects with their own workflow. A typical example is as follows: Users may annotate a primary subject by placing marks on regions that require subsequent transcription. Once a mark is submitted, it becomes a child subject with its own workflow. In this case, the secondary workflow could be a series of transcription tasks. In theory, the child subjects can continue to generate additional child subjects ad infinitum, but keep in mind that the initial goal can take exponentially longer to complete.

## Setting up your primary subjects

Primary subjects (usually images) are defined in .csv files in the `subjects` directory of your project folder:

```
my_project/
+-- subjects/
|   +-- group_dogs.csv
|   +-- group_cats.csv
|   +-- group_mice.csv
|   +-- groups.csv
```

Each csv file represents a set of subjects (we call them _ SubjectSets_). A Subject always belongs to a single SubjectSet. Multi-page documents are represented by multiple subjects associated by a single SubjectSet. A SubjectSet csv file may look like this:

```
order,file_path,thumbnail,width,height
1,http://placekitten.com/800/600/a,http://placekitten.com/200/150/a,800,600
2,http://placekitten.com/800/600/b,http://placekitten.com/200/150/b,800,600
3,http://placekitten.com/800/600/c,http://placekitten.com/200/150/c,800,600
...
```

The columns are as follows:

* `order` - _Integer_ - the sequence of the subjects
* `file_path` - _String_ - the URL to the full media file
* `thumbnail` - _String_ - the URL to the thumbnail image of the media file
* `width` - _Integer_ - width in pixels of media file
* `height` - _Integer_ - height in pixels of media file


