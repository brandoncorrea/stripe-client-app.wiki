# Update a Product


## Curl Request
This is a POST request. The Product ID must be passed in to the url. The -u represents the API key.

```curl
curl https://api.stripe.com/v1/products/prod_JUVoTvXGvmdSzi \
  -u sk_test_51IrVNZG7Ju0h24cElyUi1yo3hHgBBJsBgGoTVmfb6d5Uzih6ChX44zEqy6Bqhm6ArxVFGRfns98dVHCcykEN40ld00kBUJPQxr: \
  -d "metadata[order_id]"=6735
```

## Example Request Object
All values are optional.

```json
{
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