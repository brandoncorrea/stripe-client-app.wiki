# Create a Product

When creating a product, the only required parameter is the name; everything else is optional.

## Curl Example:
The -u value represents the API key.

```curl
curl https://api.stripe.com/v1/products \
  -u sk_test_51IrVNZG7Ju0h24cElyUi1yo3hHgBBJsBgGoTVmfb6d5Uzih6ChX44zEqy6Bqhm6ArxVFGRfns98dVHCcykEN40ld00kBUJPQxr: \
  -d name="Gold Special"
```

## Example Request Object
```json
{
  "id": "prod_JUVRMRWQb8la48",
  "active": true,
  "description": "Comfortable gray cotton t-shirt",
  "images": [],
  "metadata": {},
  "name": "T-shirt",
  "package_dimensions": null,
  "shippable": null,
  "statement_descriptor": null,
  "unit_label": null,
  "url": null
}
```