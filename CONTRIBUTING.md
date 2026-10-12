# Contributing (WIP)

*The repo is work in progress. This version of the contributing file is not what'll be handed off this needs to be modified later.*

## Submitting Changes

Work on a separate branch and work on one specific section. Create a pull request before submitting changes. Jesus will look it over. Commits and PRs need to be concise on what they're doing. Ex "more information for about section", "more details for competitiongs". Avoid "changes" and "rewrote all the files".

## Development

You will need to install npm on your system, the rest is handled by it. If on Windows you'll need the installer, for Unix you'll need the install script. Find what you need at [nodejs.org](https://nodejs.org). **Don't upgrade the node version of the project if it asks you to.**

```sh
npm install # this will pull the requirements

npm run dev # this runs the server for you to view changes at https://localhost:5173

npm run build # this will run the build, use this to make sure there aren't build errors before pushing
```

## Structural Plan

The goal for this site is that every piece of information is modular and can be added/removed/edited using content `json` files in the `src/assets/content` directory.

Json files are in the strucure of:

```json
{
    "firstName": "John",
    "lastName": "Doe",
    "list": [ "item1", "item2", "item3" ]
}
```

A common structure that I'm using is a list of files:

```json
{
    "list": [
        {
            "name": "object1",
            "trait": "something"
        },
        {
            "name": "object2",
            "trait": "something"
        }
    ]
}
```

**The actual structure of each content file is not hard in place. Feel free to modify them as needed but make sure that the structure is consistent.**

## To Do

- [ ] Structure changes
- [ ] Images
- [ ] More information
- [ ] Styling
- [ ] Order
- [ ] Extra