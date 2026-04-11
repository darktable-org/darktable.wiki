## AI Model Integration Policy

This page defines the scope and principles for integrating AI models into Darktable.

Darktable is intended to remain a tool for photographic development and enhancement. AI integration must support the improvement of captured images without altering their semantic content or introducing elements that were not present in the original scene.

## Supported Use Cases

The following categories of AI-assisted tools are considered appropriate:

### 1. Editing Assistance

AI may be used to assist user-driven workflows without modifying image content autonomously.

- Assistance in creating and refining drawn masks.
- Edge detection or subject segmentation to accelerate manual selections.

### 2. Image Restoration and Correction

AI models may correct defects or limitations introduced by capture devices or aging media, provided they do not alter the scene content.

Examples include:

- **Denoising**: reducing sensor noise in low-light or high-ISO images.
- **Super-resolution (upscaling)**: improving perceived sharpness or resolution without hallucinating new structures.
- **Deblurring**: compensating for motion blur or slight focus issues.
- **Artifact removal**: reducing compression artifacts (e.g., JPEG blocking).
- **Dust and scratch removal**: cleaning scanned film or prints.
- **Color restoration**: correcting fading in digitized old photographs.
- **Structure-based inpainting**: analyzing surrounding texture and structure to fill the removed region. Practically, this means removing power lines, a trash bin, or even a passerby from a street shot. The result is determined by the existing image content; no new scene elements are invented. Retouch can already do this kind of work, but not always quickly or easily.

## Unsupported Use Cases

The following types of AI models are explicitly out of scope:

- **Object removal**: deleting people, objects, or scene elements.  
  - Example: removing a passerby from a street photo.
- **Object insertion**: adding new elements not present at capture time.  
  - Example: adding animals, people, or artificial objects.
- **Scene modification**: replacing or significantly altering parts of the image.  
  - Example: changing the sky, altering backgrounds, or modifying landscapes.
- **Generative transformations**: stylistic or structural changes that reinterpret the image.  
  - Example: converting a photograph into a painting-like result or changing seasons.

## Guiding Principle

All AI-assisted processing must preserve the integrity of the captured scene.

The resulting image should remain a faithful representation of what existed at the time of capture. Enhancements are acceptable only when they compensate for technical limitations or restore degraded data, not when they introduce or remove meaningful content.