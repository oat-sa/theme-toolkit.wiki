<!--
tags:
    - "Theme Toolkit: Setup"
-->

Themes are compiled with `node.js` so make sure it is installed on your sytem. 

From the project root, run `npm install`.

Create a copy of profiles.json.dist and rename it profiles.json. Customise the content according to your local environment. Each profile is composed by a source path (for *.scss files) and an destination path (for *.css files). The final profile should look about like this:

```json
    {
        "smith": {
            "src": "../tao/taoSmith/views/scss/themes",
            "dest": "../tao/taoSmith/views/css/themes"
        },
        "smith-items": {
            "src": "../tao/taoSmith/views/scss/themes/items",
            "dest": "../tao/taoSmith/views/css/themes/items"
        },
        "smith-platform": {
            "src": "../tao/taoSmith/views/scss/themes/platform",
            "dest": "../tao/taoSmith/views/css/themes/platform"
        }
    }
```

## Tasks

### Compile

```sh
	grunt compile -p=profileId
```

### Auto-compile

```sh
	grunt dev -p=profileId
```

### Options for the tasks
- `-p` profile to use, as defined in profiles.json

## Grunt built-in options
[See options in the Grunt documentation](http://gruntjs.com/using-the-cli)
