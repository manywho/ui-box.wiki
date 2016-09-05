The following instructions will walk you through the basic setup of these components in ManyWho.

### Download the Components

Save the following files to your local machine (right click on each link and select to save the page to your machine):

https://raw.githubusercontent.com/manywho/ui-box/master/box-select.js
https://raw.githubusercontent.com/manywho/ui-box/master/box-embed.js
https://raw.githubusercontent.com/manywho/ui-box/master/box-view.js

### ManyWho

1. Login to your [ManyWho account](https://flow.manywho.com/da497693-4d02-45db-bc08-8ea16d2ccbdf/play/draw2).
1. Click on the **Home** tab and click on **Assets** in the left navigation bar.
1. Click on the **Upload** button.
1. Click on **Add files** button and select the three files on your machine (saved from the section above). Alternatively, drag the three files from your computer directly on the area labelled _Drag files here_.
1. Click on the **Upload** button and wait for the files to upload.
1. Click on **Tenant** in the left navigation bar.
1. In the title section of that page, select and copy the tenant identifier (it appears on the third line of the title as a long set of alphanumeric characters and dashes).
1. Click on **Players** in the left navigation bar.
1. Click on the **New** button to create a new Player.
1. For the _Name_ of the Player, enter: box
1. For the _Base on_, select **default**. Click on the **Save** button.
1. Click on the refresh button (to the left of the **New** button), to refresh the list of Players.
1. In the drop down menu for _Select a player to edit_, select your box Player.

You should now see the full UI/Player code. This code is the complete UI framework for ManyWho. It can be extended to include new UI components using custom resources. We'll do that now with the three components in this project.

Find the script that looks like this:

```javascript
        var manywho = {
            cdnUrl: 'https://assets.manywho.com',
            initialize: function () {

                var queryParameters = manywho.utils.parseQueryString(window.location.search.substring(1));

                manywho.settings.initialize({
                    adminTenantId: 'da497693-4d02-45db-bc08-8ea16d2ccbdf',
                    playerUrl: [ location.protocol, '//', location.host, location.pathname ].join(''),
                    joinUrl: [ location.protocol, '//', location.host, location.pathname ].join('')
                });

                // Code continues...
            }
        };
```

Change the code to add custom resources as follows:

```javascript
        var manywho = {
            cdnUrl: 'https://assets.manywho.com',
            customResources: [
                'https://s3.amazonaws.com/files-manywho-com/{your tenant id}/box-select.js',
                'https://s3.amazonaws.com/files-manywho-com/{your tenant id}/box-view.js',
                'https://s3.amazonaws.com/files-manywho-com/{your tenant id}/box-embed.js'
            ],
            initialize: function () {

                var queryParameters = manywho.utils.parseQueryString(window.location.search.substring(1));

                manywho.settings.initialize({
                    adminTenantId: 'da497693-4d02-45db-bc08-8ea16d2ccbdf',
                    playerUrl: [ location.protocol, '//', location.host, location.pathname ].join(''),
                    joinUrl: [ location.protocol, '//', location.host, location.pathname ].join('')
                });

                // Code continues...
            }
        };
```

Replace the {your tenant id} with the tenant identifier you copied 