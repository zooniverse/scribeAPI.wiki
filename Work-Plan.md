# I. Core Application Development

## Subject Generation

Build backend support for generating secondary subjects when certain kinds of classifications are saved. The determiniation is made by the worfklow config, which specifies principally the `type` of subject to generate and the `method` by which the classification (potentially together with other classifications) should be used to construct the new subject.

Frontend support consists solely of the code responsible for submitting classifications to the backend endpoint and interpretting the child_subject of the response.

## Subject Retirement

Add frontend support in Mark workflow for posting a special classification to the backend with annotation `{meta_retire: true}` or `{meta_retire: false}` depending on user response to question "Is there anything left to mark on this page?". (Possible answers: "Yes",'No', "I don't know") Backend support for interpretting this special classification and incrementing/decrementing Subject.retire_count and related conditional status change.

## Subject Deletion

Similar in implementation to Subject Retirement, but occurring in other workflows and applying to all kinds of subjects, Subject Deletion allows users to invalidate a root or secondary subject. Root subjects may be invalidated that are corrupt or otherwise not appropriate for the project. Invalid secondary subjects - those presumably generated from the classifications of inexperienced users - may also be invalidated through this mechanism. 

To support this, we need frontend support for posting a special kind of classification with annotation `{meta_delete: true}`. We need backend support to detect this special kind of classification and increment Subject.delete_count and perform related conditional status change. Note invalidating a subject has complicated consequences for dependent subjects.

## Project Admin

### Subject Browser

A browsing interface for exploring all of the assets comprising a project and the data attached to them. 

User can browse all root subjects. A view for individual root subjects exists that displays all known data attached to the subject and provides a means to view all secondary subjects attached to that subject. Individual secondary subjects can be expanded to reveal their own secondary subjects, etc.

### Activity Browser

An interface providing a high-level, aggregate stats on user activity and subject progress 

### Data Export

A simple page allowing one to export all gathered data as json or csv. The format of the JSON export is informed by our internal domain model (root subjects enwrap generated subjects, enrapping other generated subjects, etc.). The CSV export resembles the original CSV subjects import but adds a column for each gathered consensus field.

Perhaps an option to make the data endpoint publicly accessible - and optionally exposed via a special "Data" tab.

## Tools

Mark:
 * Point
 * Rectangle
 * TextRow
 
Transcribe: 
 * Text
 * Number
 * Date
 * Composite

Validate:
 * ChooseBest

## Project Setup

Two methods:

### Command Line

A command line interface exists for importing project config and subjects from local directories.

### Web Bootstrap

A Web interface that detects an empty database and guides the user through the process of configuring a project, workflows, and importing subjects.

## Contextual Help

Provide a way to load in task-specific help as part of project setup and display it in the interface. We have discussed this being implemented as a special folder in the project directory that one can place html fragment files in, which can be referened by filename. Should discuss acceptable html subset, whether to use markdown, whether to support multiple tags per task, and whether to make all help fragments browseable/searchable by keyword.

## User Auth & Edit Permissions

Need to assess whether or not auth is working as developed. If it is finicky, we should identify and document the right conditions.

Need also to audit permissions including:
 * Ensure a user can not submit a validation classification on her own transcription.
 * Ensure a user can not submit a second validation classification on a subject she has already classified.
 * If a user has classified a seconary subject for deletion and she is the creator and there are no dependent classifications, consider immediate invalidation.
 * Allow a user to submit a classification on a subject that has been invalidated (i.e. race condition arising when two visitors are served same subject at once).
 * Ensure admin locked down to all but admin user including all dependent data endpoints unless project data has been published.



# II. Technical Documentation

## Common Domain Objects

Front/backend cohesion requires sharing many core concepts including:

 * Classifications
 * Subjects
 * Projects
 * Workflows
 * Tasks

## Backend API

Extensive backend documentation covering:

 * HTTP API: The complete set of endpoints exposed by the rails app, valid requests and responses
 * State Interactions: Peculiarities in backend model relationships - in particular the chain of callbacks that generate subjects and update workflow aggregates.
 * Extending: We should should consider likely developer extensions and summarize how we might go about them including: adopting a different ORM/database, exporting data in a different format (xml?), etc.

## Frontend API

This is likely the site of most developer interest. We should cover:

 * JS Class API: The models and controllers at the core of the frontend system. We should exploit the React.js concept of a clearly defined `props` interface, making this a prominent part of the component descriptions.
 * Extending: We should should consider likely developer additions including how to go about changing look'n'feel, tool behavior, when to consider adding a custom tool and how to begin, etc.




# III. User Documentation

## README.md

The rails project README should present a brief distillation of the Rationale and Getting Started pages on the website. We should encourage users to visit the main website for the best documentation, but provide enough content in the README to whet their interest.

## Website/ Forum

The website should be the principal user documentation for the project.

### Rationale

What is this? Why? Borrow a lot of language from grant docs.

### Quick Start / Getting Started

We present, in as compact and scannable a form as possible, the steps to set up a dummy project or begin setting up a custom project.

### Configuration

The full set of configuration options and concerns

### Sample Applications

Link to the sample applications we have developed to test our hypothesis - the live versions and/or sandboxed, nightly db-reset versions. See below for apps.



# IV. Sample Applications

## New Bedford Whaling Museum
## Anzac
## Emigrant Savings Bank
