---
name: image-editing-office
description: Prepare office images with crop, resize, compression, color correction, irreversible redaction, metadata cleanup, and delivery checks.
---

# Office Image Editing

Use this skill for notices, slides, reports, announcements, and archive copies that contain images.

## Workflow

1. Keep the source image unchanged and create a separate working copy.
2. Identify the target use, pixel dimensions, aspect ratio, color mode, file-size limit, and viewing distance.
3. Crop before resizing when cropping removes irrelevant content; do not stretch the image to fit.
4. Adjust brightness, contrast, white balance, and sharpness conservatively. Keep an unadjusted copy for review.
5. Redact sensitive content irreversibly before export. Crop away content that should not remain.
6. Export to a new file, then check the exported file rather than only the editing canvas.
7. Remove EXIF and other metadata unless retaining specific fields is explicitly required.

## Redaction rules

- Gaussian blur, mosaic, and black overlay can be reversible when applied to a layer. Flatten the final exported image or rasterize the redaction before delivery.
- Check the edges of cropped or covered regions for residual characters, faces, screens, badges, or reflections.
- Do not rely on hiding a layer, white rectangle, comment, or transparency.
- Treat screenshots as documents: check window titles, notifications, tabs, file paths, account names, and QR codes.

## GIMP and ImageMagick examples

Use these as command patterns after checking the installed version:

```bash
magick input.jpg -auto-orient -resize "1600x1600>" -quality 82 output.jpg
magick input.png -strip -resize "1200x1200>" output.webp
magick input.jpg -crop 1200x800+0+120 +repage -strip output.jpg
```

In GIMP, export a flattened copy and inspect the export settings for metadata. Do not overwrite the only original.

## Completion check

Run the image items in [检查清单](../../docs/检查清单.md) and record dimensions and file size in the delivery index.

