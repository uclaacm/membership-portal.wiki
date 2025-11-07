**Note: This endpoint is *partially protected*, meaning most routes require authentication but some do not.**

### `GET /app/api/v1/image`

This route **requires** authentication. It will return all `Image` objects with the `data` field filtered out.

The schema for an `Image` object is as follows:
```javascript
{
    // image UUID
    uuid: String,
    // raw image data (filtered out when fetching all images)
    data: Buffer,
    // MIME type of image (e.g. image/png)
    mimetype: String,
    // size of image (in bytes)
    size: number,
}
```

An example usage of getting all images:

```bash
$ curl -H "Authorization: Bearer <token>" localhost/app/api/v1/image
{
    "error": null,
    "images": [
        {
            "uuid": "714e70ec-9c2b-48af-9b97-b213bb81baed",
            "mimetype": "image/png",
            "size": 459384
        }, ...
    ]
}
```

### `POST /app/api/v1/image`

This route **requires** authentication, as well as **admin privileges**. It creates an image & stores it in the database. The body must be a FormData object. It must have an entry named "image" with a `File` value. Refer to the `image` object schema above for full details.

If the body was invalid, an "Bad Request" response will be issued.

### `GET /app/api/v1/image/raw/:uuid`

This route **DOES NOT** require authentication. A UUID must be specified, as this route will return the raw image data for the image associated with that UUID.

###### ***A small note:** Authentication is not required for this endpoint because it would block CSS `url()` resource calls from successfully requesting the image. This was done intentionally for backward compatibility.*

An example of getting an image by UUID:

```bash
$ curl localhost/app/api/v1/image/raw/714e70ec-9c2b-48af-9b97-b213bb81baed
<raw bytes>
```

### `DELETE /app/api/v1/image/raw/:uuid`

This route **requires** authentication, as well as **admin privileges**. A UUID must be specified, as this route will delete the image associated with this UUID from the database.