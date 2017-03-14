The Bamboo Video Platform supports creation and management of purchases, whether the purchases are made using the platform itself, or via a 3rd party service, while only using Bamboo for storing the purchase metadata.

The API calls related to purchases are explained in the [Bamboo API reference](http://docs.bamboovideo.apiary.io/#reference/purchases).

The purchase API offers 2 major services - [Purchasing](http://docs.bamboovideo.apiary.io/#reference/purchases/purchasing) and [Validating](http://docs.bamboovideo.apiary.io/#reference/purchases/validation) existing purchases.

# Purchasing
The purchasing service allows end users to purchase content using the Bamboo platform.
Purchases can be done directly with Bamboo, or using 3rd party services, while using Bamboo only to store information about who purchased what.
Purchases can also be assigned to end users manually by an administrator using the API directly.

# Listing Existing Purchases
The Bamboo API can be used to retrieve all of the purchases that are registered to an end user.
This is useful for presenting a list of available/purchased content to the end user.

### Prerequisites
* To validate a purchase, the end user must be [logged in to Bamboo](http://docs.bamboovideo.apiary.io/#reference/authentication/token/authenticate-user).

### Usage
Perform the [Purchase List API request](http://docs.bamboovideo.apiary.io/#reference/purchases/purchasing/list-all-purchases).
The request URL should look something like:

`http://mywebsite.bamboo-video.com/api/user/0/purchase?format=json`

The API response should contain all of the purchase objects currently registered to the end user. Packages will be displayed as package items, and not the content items associated with the packages.
The response should look something like:

    [
      {
        "type": 1, //the object type. 1 is a media entry
        "objectId": "<ENTRY_ID>", // the id of the purchased object.
        "service": 2 //the service used for the purchase. 2 is Bamboo, also used for storing purchases made by 3rd party services.
      },
      {...}
    ]

# Validating Purchases
Purchase validation checks whether a user has a valid purchase for an object (or a content package that includes the object) with a given ID.
This is useful for when the user wishes to consume certain content.
Before allowing the consumption of the content, we will want to check if the end user has access to it by having a valid purchase of that content.

### Prerequisites
* To validate a purchase, the end user must be [logged in to Bamboo](http://docs.bamboovideo.apiary.io/#reference/authentication/token/authenticate-user).

### Usage
Given an object ID (i.e. a media entry with the ID: 0_9jfo2eoo), Perform the [Validation API request](http://docs.bamboovideo.apiary.io/#reference/purchases/validation/validate-purchase) for the ID.
The request URL should look something like:

`http://mywebsite.bamboo-video.com/api/user/0/purchase/0_9jfo2eoo?format=json`

The API response should indicate whether the end user has access to the content, or a content package that includes the content. The response should look something like:

    {
      "result": true
    }
