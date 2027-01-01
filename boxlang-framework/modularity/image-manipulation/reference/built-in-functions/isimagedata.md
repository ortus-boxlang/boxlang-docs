# IsImageData

## Syntax

```
IsImageData( data )
```

## Arguments

| Name | Type | Required | Description                                            |
| ---- | ---- | -------- | ------------------------------------------------------ |
| data | any  | No       | Binary data, a Base64 string or a data URI to check.   |

## Returns

`Boolean`: `true` if the data decodes to an image within the size limits, otherwise `false`.

## Description

Checks image data held in memory, such as an upload or a data URI sent by a browser, without saving it first. It never reads file paths or URLs: use [IsImageFile](isimagefile.md) for those. Anything that cannot be decoded returns `false` instead of throwing.

Available since bx-image 1.19.0, on the JVM and on MatchBox.

## Example

```boxlang
// Validate a data URI before reading it
if ( IsImageData( form.imageData ) ) {
    img = ImageReadBase64( form.imageData );
}

// Binary content works too
if ( IsImageData( fileReadBinary( "uploads/file.tmp" ) ) ) {
    // ...
}
```

## Related BIFs

* IsImage
* IsImageFile
* ImageReadBase64
* ImageNew

## Notes

* The whole image is decoded, so a file with only an image header returns `false`.
* SVG content counts as an image. Check the bytes yourself if you only accept raster formats.
