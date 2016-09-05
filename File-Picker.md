The ManyWho Drawing tool does not yet support custom components directly, however, you can still work with custom components by working with the metadata. To get this component to work, there are three parts:

1. **Tag**: containing runtime information needed for the component to work.
1. **Attributes**: metadata that makes sure the component works just as you want it to.
1. **Component**: the base component configuration for storing data back to your Flow.

### Pre-requisites

1. You have installed the Box Service: https://github.com/manywho/service-box/wiki
1. You have a Value of Type: File (for the sake of these instructions, the Value is named: File)

### Tag

The Tag contains runtime information that's needed for this component to work. This component needs the client_id from Box to work. As a result, we create a Tag and an associated Value to make this work.

#### Create the Tag

1. Click on the **Home** tab and click **API** in the left navigation bar (Tools section).
1. In the _Start typing to select an endpoint_ input, paste the following: api/draw/1/element/tag
1. In the _Request_ text area on the left, paste the following JSON and click on the POST button to save the Tag.
```json
{
    "contentType": "ContentString",
    "typeElementId": null,
    "updateByName": false,
    "id": "989d0e9f-27b2-464d-8ae0-aff2eed03a4b",
    "elementType": "TAG",
    "developerName": "box_client_id",
    "developerSummary": null
}
```

#### Create the Value

1. If you're not already in the API tooling, click on the **Home** tab and click **API** in the left navigation bar (Tools section).
1. In the _Start typing to select an endpoint_ input, paste the following: api/draw/1/element/value
1. In the _Request_ text area on the left, paste the following JSON. Make sure you replace the {your client id} with the Client Id from your Box account. Click on the POST button to save the Value.

```json
{
    "isFixed": true,
    "isVersionless": false,
    "access": "PRIVATE",
    "contentType": "ContentString",
    "contentFormat": "",
    "defaultContentValue": "{your client id}",
    "defaultObjectData": null,
    "initializationOperations": null,
    "typeElementId": null,
    "typeElementDeveloperName": null,
    "updateByName": false,
    "id": "c99b903d-5d54-4606-89b2-4b8c6cc30f88",
    "elementType": "VARIABLE",
    "developerName": "Box: Client Id",
    "developerSummary": ""
}
```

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
