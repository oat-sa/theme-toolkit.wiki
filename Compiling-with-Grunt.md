<!--
parent: "Theme Toolkit"
tags:
    - "Theme Toolkit: Working with Grunt"
-->

> Theme style sheets are compiled with `node.js`.

## Setup

### Installation
Make sure `node.js` is installed on your system. Install the required files for the toolkit on the command line.

```
    npm install
```

### Profiles
The tool kit grunt task uses profiles. This allows to configure the grunt command line for several projcts in one file. Create a copy of `profiles.json.dist` and rename it `profiles.json`. Customise the content according to your local environment. Each profile is composed by a source path (for *.scss files) and an destination path (for *.css files). The final profile should look about like this:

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
    npm run compile -profile=profileId
```

### Auto-compile

```sh
    npm run dev -profile=profileId
```

### Options for the tasks
- `-profile` profile to use, as defined in profiles.json

## Internal commands

The toolkit uses [Grunt](https://gruntjs.com/) internally for processing the tasks.

You can also use the commands through `npx`

```sh
    npx grunt compile -profile=profileId
```

or

```sh
    npx grunt dev -profile=profileId
```

## Grunt built-in options
[See options in the Grunt documentation](http://gruntjs.com/using-the-cli)
