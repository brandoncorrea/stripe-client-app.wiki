# List All Products
Returns a collection of all available products.

## Curl Example

```curl
curl https://api.stripe.com/v1/products \
  -u sk_test_51IrVNZG7Ju0h24cElyUi1yo3hHgBBJsBgGoTVmfb6d5Uzih6ChX44zEqy6Bqhm6ArxVFGRfns98dVHCcykEN40ld00kBUJPQxr: \
  -d limit=3 \
  -G
```

## Example Request Object

```json
{
  "active": false,
  "created": {
    "gt": 1621119486,
    "gte": null,
    "lt": null,
    "lte": null
  },
  "ending_before": "obj_bar",
  "ids": [
    "prod_1",
    "prod_2",
    "..."
  ],
  "limit": 35,
  "shippable": true,
  "starting_after": "obj_foo",
  "url": "http://www.example.com"
}
```

## Attribute Definitions
All attributes are optional

### active (boolean)
> Only return products that are active or inactive (e.g., pass false to list all inactive products).

### created (dictionary)
> A filter on the list based on the object created field. The value can be a string with an integer Unix timestamp, or it can be a dictionary with the following options:

#### created.gt (timestamp)
> Return results where the created field is greater than this value.

#### created.gte (timestamp)
> Return results where the created field is greater than or equal to this value.

#### created.lt (timestamp)
> Return results where the created field is less than this value.

#### created.lte (timestamp)
> Return results where the created field is less than or equal to this value.

### ending_before (string)
> A cursor for use in pagination. ending_before is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, starting with obj_bar, your subsequent call can include ending_before=obj_bar in order to fetch the previous page of the list.

### ids (string[])
> Only return products with the given IDs.

### limit (number)
> A limit on the number of objects to be returned. Limit can range between 1 and 100, and the default is 10.

### shippable (boolean)
> Only return products that can be shipped (i.e., physical, not digital products).

### starting_after (string)
> A cursor for use in pagination. starting_after is an object ID that defines your place in the list. For instance, if you make a list request and receive 100 objects, ending with obj_foo, your subsequent call can include starting_after=obj_foo in order to fetch the next page of the list.

### url (string)
> Only return products with the given url.> 