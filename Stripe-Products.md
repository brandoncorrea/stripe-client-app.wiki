# Product Model

## Example

```json
{
  "id": "prod_JUVRMRWQb8la48",
  "object": "product",
  "active": true,
  "created": 1621119486,
  "description": "Comfortable gray cotton t-shirt",
  "images": [],
  "livemode": false,
  "metadata": {},
  "name": "T-shirt",
  "package_dimensions": null,
  "shippable": null,
  "statement_descriptor": null,
  "unit_label": null,
  "updated": 1621119486,
  "url": null
}
```

## Attributes
### id (string)
> Unique identifier for the object.

### active (boolean)
> Whether the product is currently available for purchase.

### description (string)
> The product’s description, meant to be displayable to the customer. Use this field to optionally store a long form explanation of the product being sold for your own rendering purposes.

### metadata (hash)
> Set of key-value pairs that you can attach to an object. This can be useful for storing additional information about the object in a structured format.

### name (string)
> The product’s name, meant to be displayable to the customer. Whenever this product is sold via a subscription, name will show up on associated invoice line item descriptions.

### object (string)
> String representing the object’s type. Objects of the same type share the same value.

### created (timestamp)
> Time at which the object was created. Measured in seconds since the Unix epoch.

### images (string[])
> A list of up to 8 URLs of images for this product, meant to be displayable to the customer.

### livemode (boolean)
> Has the value true if the object exists in live mode or the value false if the object exists in test mode.

### package_dimensions (hash)
> The dimensions of this product for shipping purposes.

### shippable (boolean)
> Whether this product is shipped (i.e., physical goods).

### statement_descriptor (string)
> Extra information about a product which will appear on your customer’s credit card statement. In the case that multiple products are billed at once, the first statement descriptor will be used.

### unit_label (string)
> A label that represents units of this product in Stripe and on customers’ receipts and invoices. When set, this will be included in associated invoice line item descriptions.

### updated (timestamp)
> Time at which the object was last updated. Measured in seconds since the Unix epoch.

### url (string)
> A URL of a publicly-accessible webpage for this product.