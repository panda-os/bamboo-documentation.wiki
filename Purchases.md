The Bamboo Video Platform supports creation and management of purchases, whether the purchases are made using the platform itself, or via a 3rd party service, while only using Bamboo for storing the purchase metadata.

The API calls related to purchases are explained in the [Bamboo API reference](https://jsapi.apiary.io/previews/bamboovideo/#reference/purchases).

The purchase API offers 2 major services - [Purchasing](https://jsapi.apiary.io/previews/bamboovideo/#reference/purchases/purchasing) and [Validating](https://jsapi.apiary.io/previews/bamboovideo/#reference/purchases/validation) existing purchases.

# Purchasing
Ultra mega super cool API. Oren is the king! Details coming soon...

# Validating Purchases
Purchase validation checks whether a user has a valid purchase for an object (or a content package that includes the object) with a given ID.
This is useful for when the user wishes to consume certain content.
Before allowing the consumption of the content, we will want to check if the end user has access to it by having a valid purchase of that content.

## Prerequisites
To validate a purchase, the user must be [logged in to Bamboo](https://jsapi.apiary.io/previews/bamboovideo/#reference/authentication/token/authenticate-user).

## Usage
Given an object ID (i.e. a media entry with the ID: 0_9jfo2eoo), Perform the [Validation API request](https://jsapi.apiary.io/previews/bamboovideo/#reference/purchases/validation/validate-purchase) for the ID.
The request URL should look something like:

`http://mywebsite.bamboo-video.com/api/user/0/purchase/0_9jfo2eoo?format=json`

The API response should indicate whether the end user has access to the content, or a content package that includes the content. The response should look something like:

    {
      "result": true
    }
