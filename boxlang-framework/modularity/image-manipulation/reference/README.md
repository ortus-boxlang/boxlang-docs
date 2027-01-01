---
description: "Comprehensive reference for all image manipulation functions in BoxLang."
icon: book
---

# Reference

Complete alphabetical reference for all image manipulation Built-In Functions (BIFs).

## Fluent Builder

The BoxLang Image Manipulation module provides a modern, fluent API through the `BoxImage` class. This chainable interface makes image manipulation code more readable and maintainable.

{% hint style="success" %}
**The Fluent API is the recommended approach** for all new image manipulation code in BoxLang.
{% endhint %}

### 🔄 Quick Reference: BIF vs Fluent API

Here's how common BIF patterns translate to the modern Fluent API:

| BIF Approach | Fluent API Equivalent |
|--------------|----------------------|
| `ImageNew("photo.jpg")` | `ImageNew("photo.jpg")` |
| `ImageResize(img, 800, 600)` | `img.resize(800, 600)` |
| `ImageScaleToFit(img, 400)` | `img.scaleToFit(400)` |
| `ImageCrop(img, 10, 10, 200, 200)` | `img.crop(10, 10, 200, 200)` |
| `ImageRotate(img, 90)` | `img.rotate(90)` |
| `ImageFlip(img, "horizontal")` | `img.flip("horizontal")` |
| `ImageSplitGrid(img, 4, 3)` | `img.splitGrid(4, 3)` |
| `ImageAddBorder(img, 5, "black")` | `img.addBorder(5, "black")` |
| `ImageSetDrawingColor(img, "red")` | `img.setDrawingColor("red")` |
| `ImageDrawText(img, "Hello", 10, 50)` | `img.drawText("Hello", 10, 50)` |
| `ImageBlur(img, 3)` | `img.blur(3)` |
| `ImageSharpen(img, 0.5)` | `img.sharpen(0.5)` |
| `ImageGrayScale(img)` | `img.grayScale()` |
| `ImageNegative(img)` | `img.negative()` |
| `ImageWrite(img, "output.jpg")` | `img.write("output.jpg")` |
| `ImageWriteBase64(img)` | `img.toBase64String()` |
| `ImageGetWidth(img)` | `img.getWidth()` |
| `ImageGetPixels(img)` | `img.getPixels()` |
| `ImageGetHeight(img)` | `img.getHeight()` |

### Chaining Example

**BIF Approach - Verbose and Procedural:**

```js
img = ImageNew("photo.jpg");
ImageResize(img, 800, 600);
ImageRotate(img, 90);
ImageAddBorder(img, 10, "black");
ImageSetDrawingColor(img, "white");
ImageDrawText(img, "© 2025", 10, 50, { font: "Arial", size: 14 });
ImageWrite(img, "output.jpg");
```

**Fluent API - Concise and Chainable:**

```js
Image("photo.jpg")
    .resize(800, 600)
    .rotate(90)
    .addBorder(10, "black")
    .setDrawingColor("white")
    .drawText("© 2025", 10, 50, { font: "Arial", size: 14 })
    .write("output.jpg");
```

---

### 📋 Method Categories

### 🎨 Creation & Loading

- `Image()` / `ImageNew()` - Create/load images from file, URL, base64, or create blank canvas
- `ImageReadBase64()` - Load image from base64 string

### ✂️ Transformations

- `resize()` - Resize to specific dimensions
- `scaleToFit()` - Scale proportionally to fit within bounds
- `crop()` - Extract a rectangular region
- `rotate()` - Rotate by angle
- `flip()` / `transpose()` - Flip horizontally/vertically/diagonally, or rotate in 90° increments
- `shear()` - Apply shear transformation
- `splitGrid()` - Split image into a grid of tiles

### 🎨 Effects & Filters

- `blur()` - Apply blur effect
- `sharpen()` - Sharpen the image
- `grayScale()` - Convert to grayscale
- `negative()` - Create negative
- `overlay()` - Overlay another image
- `paste()` - Paste image at position

### 🖌️ Drawing

- `setDrawingColor()` - Set drawing color
- `setDrawingStroke()` - Set stroke style
- `setDrawingTransparency()` - Set transparency
- `setAntiAliasing()` - Enable/disable anti-aliasing
- `setBackgroundColor()` - Set background color
- `drawText()` - Draw text
- `drawLine()` - Draw line
- `drawRect()` - Draw rectangle
- `drawRoundRect()` - Draw rounded rectangle
- `drawOval()` - Draw oval/circle
- `drawArc()` - Draw arc
- `drawPoint()` - Draw point
- `clearRect()` - Clear rectangle area

### 🎀 Decorations

- `addBorder()` - Add border around image

### 💾 Output

- `write()` - Write to file (format auto-detected from extension)
- `toBase64String()` - Export as base64 string (format auto-detected, overridable)
- `getBlob()` - Get raw byte array
- `getBufferedImage()` - Get Java BufferedImage

### ℹ️ Information

- `getWidth()` - Get image width
- `getHeight()` - Get image height
- `info()` - Get comprehensive image info
- `getExifMetadata()` / `getExifTag()` - Read EXIF metadata
- `getIPTCMetadata()` / `getIPTCTag()` - Read IPTC metadata
- `setExifTag()` / `setExifMetaData()` / `setIPTCTag()` / `setIPTCMetaData()` - Set metadata on encoded image output (1.17.0+)
- `setXMP()` / `getXMP()` / `removeMetadata()` - Manage explicitly set image metadata (1.17.0+)

For lossless file-level edits, use [ImageReadMetadata](built-in-functions/imagereadmetadata.md) or [ImageStripMetadata](built-in-functions/imagestripmetadata.md). See the [metadata guide](../metadata.md) for supported formats and persistence rules.

### ⚡ Utilities (BIF only)

- `ImageGenerateCaptcha()` - Generate CAPTCHA images with configurable difficulty
- `ImageQRCodeGenerate()` / `ImageQRCodeRead()` - Generate QR codes and read them back
- `ImageWriteToBrowser()` - Stream image to HTTP response
- `GetReadableImageFormats()` / `GetWriteableImageFormats()` - List supported formats (includes WebP, GIF, BMP, TIFF)

---

### 🚀 Complete Example

Here's a real-world example showing the power of method chaining:

```js
// Create a thumbnail with watermark
ImageNew("products/large-photo.jpg")
    .scaleToFit(400)
    .addBorder(2, "##cccccc")
    .setDrawingColor("white")
    .setDrawingTransparency(70)
    .fillRect(0, img.getHeight() - 30, img.getWidth(), 30)
    .setDrawingColor("##333333")
    .setDrawingTransparency(0)
    .drawText("© MyCompany 2025", 10, img.getHeight() - 10, {
        font: "Arial",
        size: 12,
        style: "bold"
    })
    .write("products/thumbnails/photo-thumb.jpg");
```

## BIF Quick Reference Table

| Function | Category | Member Function | Description |
|----------|----------|-----------------|-------------|
| `GetReadableImageFormats()` | Utilities | N/A | Get array of readable image formats |
| `GetWriteableImageFormats()` | Utilities | N/A | Get array of writeable image formats |
| `ImageAddBorder()` | Transformations | `img.addBorder()` | Add border to image |
| `ImageBlur()` | Filters | `img.blur()` | Apply Gaussian blur |
| `ImageClearRect()` | Drawing | `img.clearRect()` | Clear rectangular area |
| `ImageCopy()` | Creation | `img.copy()` | Create copy of image |
| `ImageCrop()` | Transformations | `img.crop()` | Crop image to region |
| `ImageDrawArc()` | Drawing | `img.drawArc()` | Draw arc or pie slice |
| `ImageDrawBeveledRect()` | Drawing | `img.drawBeveledRect()` | Draw beveled rectangle |
| `ImageDrawCubicCurve()` | Drawing | `img.drawCubicCurve()` | Draw cubic Bézier curve |
| `ImageDrawLine()` | Drawing | `img.drawLine()` | Draw straight line |
| `ImageDrawLines()` | Drawing | `img.drawLines()` | Draw multiple connected lines |
| `ImageDrawOval()` | Drawing | `img.drawOval()` | Draw oval or circle |
| `ImageDrawPoint()` | Drawing | `img.drawPoint()` | Draw single point |
| `ImageDrawQuadraticCurve()` | Drawing | `img.drawQuadraticCurve()` | Draw quadratic Bézier curve |
| `ImageDrawRect()` | Drawing | `img.drawRect()` | Draw rectangle |
| `ImageDrawRoundRect()` | Drawing | `img.drawRoundRect()` | Draw rounded rectangle |
| `ImageDrawText()` | Drawing | `img.drawText()` | Draw text string |
| `ImageFlip()` | Transformations | `img.flip()` | Flip image vertically/horizontally |
| `ImageGetBlob()` | Properties | `img.getBytes()` | Get image as byte array |
| `ImageGetBufferedImage()` | Properties | `img.getBufferedImage()` | Get Java BufferedImage |
| `ImageGetExifMetadata()` | Metadata | `img.getExifMetadata()` | Get all EXIF metadata |
| `ImageGetExifTag()` | Metadata | `img.getExifTag()` | Get specific EXIF tag |
| `ImageGetHeight()` | Properties | `img.getHeight()` | Get image height |
| `ImageGetIPTCMetadata()` | Metadata | `img.getIPTCMetadata()` | Get all IPTC metadata |
| `ImageGetIPTCTag()` | Metadata | `img.getIPTCTag()` | Get specific IPTC tag |
| `ImageGetPixels()` | Properties | `img.getPixels()` | Get every pixel as luma values or `[r, g, b, a]` arrays |
| `ImageGetWidth()` | Properties | `img.getWidth()` | Get image width |
| `ImageGrayScale()` | Filters | `img.grayScale()` | Convert to grayscale |
| `ImageInfo()` | Properties | `img.info()` | Get comprehensive image info |
| `ImageMeasureText()` | Drawing | `img.measureText()` | Measure rendered text size |
| `ImageNegative()` | Filters | `img.negative()` | Invert colors |
| `ImageNew()` | Creation | N/A | Create new image |
| `ImageOverlay()` | Compositing | `img.overlay()` | Blend two images |
| `ImagePaste()` | Compositing | `img.paste()` | Paste image at position |
| `ImageQRCodeGenerate()` | Creation | `"text".toQRCode()` | Generate QR code image |
| `ImageQRCodeRead()` | Output | `img.readQRCode()` | Read the text from a QR code |
| `ImageRead()` | Creation | N/A | Read image from file |
| `ImageReadBase64()` | Creation | N/A | Read image from Base64 |
| `ImageRegisterFont()` | Configuration | N/A | Register a TTF/OTF font file, returns the family |
| `ImageResize()` | Transformations | `img.resize()` | Resize to dimensions |
| `ImageRotate()` | Transformations | `img.rotate()` | Rotate by angle |
| `ImageGenerateCaptcha()` | Creation | N/A | Generate CAPTCHA image |
| `ImageRotateDrawingAxis()` | Drawing | `img.rotateDrawingAxis()` | Rotate coordinate system |
| `ImageScaleToFit()` | Transformations | `img.scaleToFit()` | Scale to fit dimensions |
| `ImageSplitGrid()` | Utilities | `img.splitGrid()` | Split image into tile grid |
| `ImageSetAntiAliasing()` | Configuration | `img.setAntialiasing()` | Enable/disable antialiasing |
| `ImageSetBackgroundColor()` | Configuration | `img.setBackgroundColor()` | Set background color |
| `ImageSetDrawingColor()` | Configuration | `img.setDrawingColor()` | Set drawing color |
| `ImageSetDrawingGradient()` | Configuration | `img.setDrawingGradient()` | Linear gradient paint |
| `ImageSetDrawingStroke()` | Configuration | `img.setDrawingStroke()` | Set stroke properties |
| `ImageSetDrawingTransparency()` | Configuration | `img.setDrawingTransparency()` | Set transparency level |
| `ImageSharpen()` | Filters | `img.sharpen()` | Sharpen image |
| `ImageShear()` | Transformations | `img.shear()` | Shear/skew image |
| `ImageShearDrawingAxis()` | Drawing | `img.shearDrawingAxis()` | Shear coordinate system |
| `ImageTranslate()` | Transformations | `img.translate()` | Move image position |
| `ImageTranslateDrawingAxis()` | Drawing | `img.translateDrawingAxis()` | Move coordinate system |
| `ImageWrite()` | Output | `img.write()` | Write image to file |
| `ImageWriteBase64()` | Output | `img.writeBase64()` | Convert to Base64 string |
| [`ImageReadMetadata()`](built-in-functions/imagereadmetadata.md) | Metadata | N/A | Read a metadata handle without decoding pixels |
| [`ImageStripMetadata()`](built-in-functions/imagestripmetadata.md) | Metadata | N/A | Strip file metadata without re-encoding |
| [`ImageSetExifTag()`](built-in-functions/imagesetexiftag.md) | Metadata | `img.setExifTag()` | Set one EXIF tag |
| [`ImageSetExifMetaData()`](built-in-functions/imagesetexifmetadata.md) | Metadata | `img.setExifMetaData()` | Set EXIF tags from a struct |
| [`ImageSetIPTCTag()`](built-in-functions/imagesetiptctag.md) | Metadata | `img.setIPTCTag()` | Set one IPTC tag |
| [`ImageSetIPTCMetaData()`](built-in-functions/imagesetiptcmetadata.md) | Metadata | `img.setIPTCMetaData()` | Set IPTC tags from a struct |
| [`ImageSetXMP()`](built-in-functions/imagesetxmp.md) | Metadata | `img.setXMP()` | Replace the XMP packet |
| [`ImageGetXMP()`](built-in-functions/imagegetxmp.md) | Metadata | `img.getXMP()` | Read the XMP packet |
| [`ImageRemoveMetadata()`](built-in-functions/imageremovemetadata.md) | Metadata | `img.removeMetadata()` | Remove metadata types |
| `IsImage()` | Validation | N/A | Check if variable is image |
| [`IsImageData()`](built-in-functions/isimagedata.md) | Validation | N/A | Check if binary or Base64 data is an image |
| `IsImageFile()` | Validation | N/A | Check if file is valid image |
