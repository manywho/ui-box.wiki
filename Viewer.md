The ManyWho Drawing tool does not yet support custom components directly, however, you can still work with custom components by working with the metadata. To get this component to work, there are two parts:

1. **Tag**: containing runtime information needed for the component to work.
1. **Component**: the base component configuration for storing data back to your Flow.

## Pre-requisites

1. You have installed the Box Service: https://github.com/manywho/service-box/wiki
1. You have a Value of Type: File (for the sake of these instructions, the Value is named: File)

## Tag

The Tag contains runtime information that's needed for this component to work. This component needs the view_url from Box to work. As a result, we create a Tag and an associated Value to make this work.

#### Create the Tag

1. Click on the **Home** tab and click **API** in the left navigation bar (Tools section).
1. In the _Start typing to select an endpoint_ input, paste the following: **api/draw/1/element/tag**
1. In the _Request_ text area on the left, paste the following JSON and click on the POST button to save the Tag.
```json
{
    "contentType": "ContentString",
    "typeElementId": null,
    "updateByName": false,
    "id": "0741bf51-1c6b-4837-a7e1-b2a5127bd34d",
    "elementType": "TAG",
    "developerName": "box_view_url",
    "developerSummary": null
}
```

#### Create the Value

1. If you're not already in the API tooling, click on the **Home** tab and click **API** in the left navigation bar (Tools section).
1. In the _Start typing to select an endpoint_ input, paste the following: **api/draw/1/element/value**
1. In the _Request_ text area on the left, paste the following JSON. Make sure you replace the **{your view url}** with the View Url from your Box account. Click on the **POST** button to save the Value.

```json
{
    "isFixed": false,
    "isVersionless": false,
    "access": "PRIVATE",
    "contentType": "ContentString",
    "contentFormat": "",
    "defaultContentValue": "{your view url}",
    "defaultObjectData": null,
    "initializationOperations": null,
    "typeElementId": null,
    "typeElementDeveloperName": null,
    "updateByName": false,
    "id": "0cb02e18-598b-427e-887b-6d4fb1bbad35",
    "elementType": "VARIABLE",
    "developerName": "Box: View Url",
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
1. For the _componentType_ property, change the value from _presentation_ to: **box_view**
1. For the _width_ property, change the value from : 500
1. For the _height_ property, change the value from : 600
1. Delete the line for: **content**
1. For the _tags_ property, change it as follows:
```json
"tags": [
    {
        "valueElementToReferenceId": {
            "id": "0cb02e18-598b-427e-887b-6d4fb1bbad35",
            "typeElementPropertyId": null,
            "command": ""
        },
        "tagElementId": "0741bf51-1c6b-4837-a7e1-b2a5127bd34d"
    }
]
```

Click on the **Save** button when done.

The component is now all set. The Box View Url will determine the file that will be presented to the end user.

## Attributes

The attributes for this component follow the customization parameters listed in the Box documentation here: https://docs.box.com/docs/box-embed. For example, if you want to set the sort the files, you simply create an attribute called **_sort_** and set the value to **_name_**.