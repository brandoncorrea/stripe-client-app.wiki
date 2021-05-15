# Delete a Product


## Curl Example
```curl
curl https://api.stripe.com/v1/products/prod_JUWAQ69ZdcfTDP \
  -u sk_test_51IrVNZG7Ju0h24cElyUi1yo3hHgBBJsBgGoTVmfb6d5Uzih6ChX44zEqy6Bqhm6ArxVFGRfns98dVHCcykEN40ld00kBUJPQxr: \
  -X DELETE
```

## Response Example
```json
{
  "id": "prod_JUWAQ69ZdcfTDP",
  "object": "product",
  "deleted": true
}
```