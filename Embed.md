The ManyWho Drawing tool does not yet support custom components directly, however, you can still work with custom components by working with the metadata. To get this component to work, there are three parts:

1. **Tag**: containing runtime information needed for the component to work.
1. **Component**: the base component configuration for storing data back to your Flow.
1. **Attributes**: metadata that makes sure the component works just as you want it to.

## Pre-requisites

1. You have installed the Box Service: https://github.com/manywho/service-box/wiki
1. You have a Value of Type: File (for the sake of these instructions, the Value is named: File)

## Tag

The Tag contains runtime information that's needed for this component to work. This component needs the shared_link from Box to work. As a result, we create a Tag and an associated Value to make this work.

#### Create the Tag

1. Click on the **Home** tab and click **API** in the left navigation bar (Tools section).
1. In the _Start typing to select an endpoint_ input, paste the following: **api/draw/1/element/tag**
1. In the _Request_ text area on the left, paste the following JSON and click on the POST button to save the Tag.
```json
{
    "contentType": "ContentString",
    "typeElementId": null,
    "updateByName": false,
    "id": "843500b4-3107-4697-bacc-933b80cddbb4",
    "elementType": "TAG",
    "developerName": "box_shared_link",
    "developerSummary": null
}
```

#### Create the Value

1. If you're not already in the API tooling, click on the **Home** tab and click **API** in the left navigation bar (Tools section).
1. In the _Start typing to select an endpoint_ input, paste the following: **api/draw/1/element/value**
1. In the _Request_ text area on the left, paste the following JSON. Make sure you replace the **{your shared link}** with the Shared Link from your Box account. Click on the **POST** button to save the Value.

```json
{
    "isFixed": true,
    "isVersionless": false,
    "access": "PRIVATE",
    "contentType": "ContentString",
    "contentFormat": null,
    "defaultContentValue": "{your shared link}",
    "defaultObjectData": null,
    "initializationOperations": null,
    "typeElementId": null,
    "typeElementDeveloperName": null,
    "updateByName": false,
    "id": "7627aaf7-0a89-4121-8db8-a96be794fd5d",
    "elementType": "VARIABLE",
    "developerName": "Box: Shared Link",
    "developerSummary": ""
}
```

## Component

At this point, we have the re-usable Tag and a Value that holds the Box Shared Link needed for the component to function. The next step is to create the component in a Page Layout. For the purpose of these instructions, it is assumed you know how to build a Page Layout in ManyWho.

As the ManyWho Drawing tool does not directly support custom components, we can use a 'similar' component and then change the configuration. In this case, the _Presentation_ component should be used.

1. Drag a _Presentation_ component into your Page Layout.
1. Enter a **Name** for the component.
1. Enter any **Name** for the component for now (e.g. 'blah').
1. Save the component.
1. Click on the Save button in the right navigation bar to Save the Page Layout.
1. In the right navigation bar, click on the Edit Metadata.
1. In the presented JSON metadata, find your component.
1. For the _componentType_ property, change the value from _presentation_ to: **box_embed**
1. For the _width_ property, change the value from : 500
1. For the _height_ property, change the value from : 600
1. Delete the line for: **content**
1. For the _tags_ property, change it as follows:
```json
"tags": [
    {
        "valueElementToReferenceId": {
            "id": "7627aaf7-0a89-4121-8db8-a96be794fd5d",
            "typeElementPropertyId": null,
            "command": ""
        },
        "tagElementId": "843500b4-3107-4697-bacc-933b80cddbb4"
    }
]
```

Click on the **Save** button when done.

The component is now all set. The Box Shared Link will determine the folder that will be presented to the end user.

## Attributes

```json
"attributes": {
  "borderless": false,
  "striped": false,
  "radio": false,
  "outcomes": "icons",
  "classes": ".myclass1 .myclass2",
  "pagination": false,
  "paginationSize": 10
}
```

Key | Value | Description
--- | ----- | -----------
borderless | true or false | Removes all vertical borders, removes `table-bordered` class
striped | true or false | Adds a background color to every other row, adds the `table-striped` class
radio | true or false | Adds an extra column at the beginning of the table with a radio button input for each row. Multi-select tables will display checkboxes.
classes | strings | Custom class names that will be added to the `table-container` element
pagination | true or false | Enable pagination if the table is bound to a list of items
paginationSize | number | Set the number of items displayed on each "page" of this table. Set to zero to display all items (if supported by the Service the table is loading data from)
