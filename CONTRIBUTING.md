# Contributing (WIP)

*The repo is work in progress. This version of the contributing file is not what'll be handed off this needs to be modified later.*

## Submitting Changes

Work on a separate branch and work on one specific section. Create a pull request before submitting changes. Jesus will look it over.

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