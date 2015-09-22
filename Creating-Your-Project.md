The first step to configuring your project, is to create your project directory and files.

## Create your project directory and files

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

## Enter Project Details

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

Next step: [Create your project workflows](Project-workflows)