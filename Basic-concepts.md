## Menu API

The Menu API is a microservice to configure the dishes in the restaurant menu. The dishes can be organized into categories, with the possibility of customization according to the options set by the establishment for each category.

### Image display

API always serves JPEG images with a few display options.

| Display   | Resolution | Quality | DPI | Average | Purpose                                    |
| --------- | ---------- | ------- | --- | ------- | ------------------------------------------ |
| Cover     | 1920x1280  | 90%     | 72  | ~500KB  | Full-screen presentation (e.g. menu board) |
| Standard  | 720x480    | 90%     | 72  | ~100KB  | Normal use within the app                  |
| Thumbnail | 72x48      | 20%     | 72  | ~2KB    | Useful to create progressive image loading |

The `thumbnail` is automatically generated whenever the `standard` image size is created and cannot be changed directly.

### Image upload

API accepts images up to 5 MB in size. All images are optimized to 72 DPI on the fly. In addition, images will be resized when saved at a higher resolution to fit the display option.

### Image types

The API only supports images in JPG or PNG format. Any other type will be rejected.
