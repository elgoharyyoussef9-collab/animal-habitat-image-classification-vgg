# Animal Classification with Attributes – VGG Annotation Project

## Overview
This project focuses on annotating animal images using image-level labels and attributes.
The dataset was annotated with the VGG Image Annotator (VIA) and is designed for classification
and metadata-based learning tasks.

## Task Type
- Image classification
- Image-level attribute annotation

## Dataset Structure
Images are organized into folders based on habitat category:

- desert
- marine
- savanna
- arctic

Each image belongs to one habitat folder and contains multiple descriptive attributes.

## Annotated Attributes
For each image, the following attributes were annotated using VIA:

- **animal_name**: name of the animal
- **habitat**: natural living environment
- **endangered_status**: endangered / not endangered
- **reproduction**: reproduction type (e.g. sexual, asexual, oviparous, viviparous)
- **lifespan**: approximate lifespan category
- **trophic_category**: herbivore / carnivore / omnivore

## Annotation Methodology
- Image-level annotation only
- Attributes stored as metadata per image
- Consistent attribute values across the dataset
- Images with unclear animal identity were excluded

## Annotation Tool
- VGG Image Annotator (VIA)

## Annotation Output
- VIA JSON annotation file
- Stored in the `annotations/` directory

## Potential Applications
- Animal classification models with auxiliary attributes
- Wildlife metadata analysis
- Educational machine learning datasets

## Notes
This dataset was created for portfolio and educational purposes to demonstrate
image classification and attribute-based annotation workflows.
