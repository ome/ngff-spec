---
title: Next-generation file format specification
short_title: OME-Zarr
authors: " "
---

# Version 0.9.dev2
(ngff-spec-0.9.dev2)=

**Feedback:** [Forum](https://forum.image.sc/tag/ome-ngff), [Github](https://github.com/ome/ngff/issues)

```{include} _authors.md
```


**Editor:** Josh Moore, ([German BioImaging e.V.](https://gerbi-gmb.de)), [<img src="https://upload.wikimedia.org/wikipedia/commons/0/06/ORCID_iD.svg" alt="ORCID iD" height=12 width=12 style="vertical-align: middle;"/>](https://orcid.org/0000-0003-4028-811X)

## Abstract

This document contains next-generation file format (NGFF) specifications for storing bioimaging data in the cloud.
All specifications are submitted to the <https://image.sc> community for review.

## Status of This Document

The working title version of this specification is 0.9.dev2.
Migration scripts will be provided between numbered versions.
Data written with these latest changes will not necessarily be supported.

The conventions and specifications defined in this document
are designed to enable next-generation file formats to represent
the same bioimaging data that can be represented in [OME-TIFF](http://www.openmicroscopy.org/ome-files/) and beyond.

## Document conventions

The key words “MUST”, “MUST NOT”, “REQUIRED”, “SHALL”, “SHALL NOT”, “SHOULD”, “SHOULD NOT”, “RECOMMENDED”, “MAY”, and “OPTIONAL”
are to be interpreted as described in [RFC 2119](https://tools.ietf.org/html/rfc2119).

<p>
<dfn>Transitional</dfn> metadata is added to the specification with the intention of removing it in the future.
Implementations may be expected (MUST) or encouraged (SHOULD) to support the reading of the data,
but writing will usually be optional (MAY).
Examples of transitional metadata include custom additions by implementations that are later submitted as a formal specification.
(See [bioformats2raw](#bf2raw))
</p>

Some of the JSON examples in this document include comments.
However, these are only for clarity purposes and comments MUST NOT be included in JSON objects.

## Storage format

OME-Zarr is implemented using the Zarr format as defined by the
[version 3 of the Zarr specification](https://zarr-specs.readthedocs.io/en/latest/v3/core/v3.0.html).
All features of the Zarr format including codecs, chunk grids, chunk key encodings, data types and storage transformers
MAY be used with OME-Zarr unless explicitly disallowed in this specification.

An overview of the layout of an OME-Zarr fileset should make understanding the following metadata sections easier.
The hierarchy is represented here as it would appear locally
but could equally be stored on a web server to be accessed via HTTP or in object storage like S3 or GCS.

### Images

The following layout describes the expected Zarr hierarchy for images with multiple levels of resolutions and optionally associated labels.
Note that the number of dimensions is variable and that axis names are arbitrary, see [multiscales metadata](#multiscales-md) for details.

```text
├── 123.zarr                  # One OME-Zarr image (id=123).
│   ...
│
└── 456.zarr                  # Another OME-Zarr image (id=456).
    │
    ├── zarr.json             # Each image is a Zarr group of other groups and arrays.
    │                         # Group level attributes are stored in the `zarr.json` file and include
    │                         # "multiscales" and "omero" (see below).
    │
    ├── s0                    # Each multiscale level is stored as a separate Zarr array,
    │   ...                   # which is a folder containing chunk files which compose the array.
    ├── n                     # The name of the array is arbitrary with the ordering defined
    │   │                     # by the "multiscales" metadata, but is often a sequence starting at 0.
    │   │                     # All arrays must have the same datatype and number of dimensions.
    │   │
    │   ├── zarr.json
    │   │
    │   └─ ...                # Chunks are stored conforming to the Zarr array specification and
    │                         # metadata as specified in the array's `zarr.json`.
    │
    └── labels
        │
        ├── zarr.json         # The labels group is a container which holds an array of labels to make the objects easily discoverable
        │                     # All labels will be listed in `zarr.json` e.g. `{ "labels": [ "original/0" ] }`
        │                     # Each dimension of the label should be either the same as the
        │                     # corresponding dimension of the image, or `1` if that dimension of the label
        │                     # is irrelevant.
        │
        └── original          # Intermediate folders are permitted but not necessary and currently contain no extra metadata.
            │
            └── 0             # Multiscale, labeled image. The name is unimportant but is registered in the "labels" group above.
                ├── zarr.json # Zarr Group which is both a multiscaled image as well as a labeled image.
                │             # Metadata of the related image and as well as display information under the "image-label" key.
                │
                ├── s0        # Each multiscale level is stored as a separate Zarr array, as above, but only integer values
                └── ...       # are supported.
```

### High-content screening

The following specification defines the hierarchy for a high-content screening
dataset. Three groups MUST be defined above the images:

- the group above the images defines the well and MUST implement the [well specification](#well-md).
    All images contained in a well are fields of view of the same well
- the group above the well defines a row of wells
- the group above the well row defines an entire plate i.e. a two-dimensional collection of wells organized in rows and columns.
    It MUST implement the [plate specification](#plate-md)

A well row group SHOULD NOT be present if there are no images in the well row.
A well group SHOULD NOT be present if there are no images in the well.

```text
.
│
└── 5966.zarr                 # One OME-Zarr plate (id=5966)
    ├── zarr.json             # Implements "plate" specification
    ├── A                     # First row of the plate
    │   ├── zarr.json
    │   │
    │   ├── 1                 # First column of row A
    │   │   ├── zarr.json     # Implements "well" specification
    │   │   │
    │   │   ├── 0             # First field of view of well A1
    │   │   │   │
    │   │   │   ├── zarr.json # Implements "multiscales", "omero"
    │   │   │   ├── s0        # Resolution levels
    │   │   │   ├── ...
    │   │   │   └── labels    # Labels (optional)
    │   │   └── ...           # Other fields of view
    │   └── ...               # Other columns
    └── ...                   # Other rows
```

(scene-format)=
### Scene

The following specification describes the hierarchy of Zarr groups for a scene dataset.
The group above the images defines a scene, which is a collection of images that share a spatial relationship with each other (see [coordinate transformations metadata](#coord-trafo-md)).
It MUST implement the [scene specification](#scene-md).

For transformations that store data or parameters in a Zarr array,
those Zarr arrays SHOULD be stored in a Zarr group on the same level as images called "coordinateTransformations".

<pre>
store.zarr                      # One scene dataset
│
├── zarr.json                   # coordinate transformations describing the relationship between two image coordinate systems
│                               # are stored in the "scene" object here.
│                               # I.e., transformations between coordinate systems in the 'volume' and 'crop' multiscale images are stored here.
│
├── coordinateTransformations   # transformations that use array storage for their parameters should go in a Zarr group named "coordinateTransformations".
│   └── displacements           # for example, a Zarr array containing a displacement field
│       └── zarr.json
│
├── volume
│   ├── zarr.json               # Implements "multiscales"
│   ├── scale0                  # Resolution levels
│   ├── scale1
│   ├── ...
│   └── labels                  # Labels (optional)
└── crop
    ├── zarr.json               # Implements "multiscales"
    ├── scale0                  # Resolution levels
    ├── scale1
    ├── ...
    └── labels                  # Labels (optional)
</pre>

(metadata)=
## OME-Zarr Metadata

The "OME-Zarr Metadata" contains metadata keys as specified below for discovering certain types of data, especially images.

The OME-Zarr Metadata is stored in the various `zarr.json` files throughout the above array hierarchy.
The OME-Zarr Metadata version MUST be consistent within a hierarchy.

The group `attributes` MUST contain a key `ome`. The value of the `ome` key MUST be a JSON
object that MUST contain a `version` key, the value of which MUST be a string specifying the version of the OME-Zarr specification defined by [this document](#ngff-spec-0.9.dev2).

```jsonc
{
  // ...
  "attributes": {
    "ome": {
      "version": "0.9.dev2",
      // ...
    }
  }
}
```

(coordinate-systems-md)=
### "coordinateSystems" metadata

(object-coordinatesystem)=
:::{table} Object: CoordinateSystem

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `name` | MUST | string, non-empty | Used to identify the coordinate system. |
| `axes` | MUST | array of [Axis](#object-axis) | Information about each array dimension. |

:::

A coordinate system is a JSON object with a `name` field and an `axes` field.
Every coordinate system:
- MUST contain the field `name`.
  The value MUST be a non-empty string that is unique among all entries in a `coordinateSystems` array.
- MUST contain the field `axes`, whose value is an array of valid `axes` (see below).
The elements of `axes` correspond to the index of each array dimension and coordinates for points in that coordinate system.
For the below example, the `x` dimension is the last dimension.
The "dimensionality" of a coordinate system is indicated by the length of its `axes` array.
The `volume_micrometers` example coordinate system below is three dimensional (3D).

:::{dropdown} Example

Coordinate Systems metadata example

```json
{
    "name" : "volume_micrometers",
    "axes" : [
        {"name": "z", "type": "space", "unit": "micrometer"},
        {"name": "y", "type": "space", "unit": "micrometer"},
        {"name": "x", "type": "space", "unit": "micrometer"}
    ]
}
```
:::

The axes of a coordinate system (see below) give information
about the types, units, and other properties of the coordinate system's dimensions.
Axis names may contain semantically meaningful information, but can be arbitrary.
As a result, two coordinate systems that have identical axes in the same order
may not be "the same" in the sense that measurements at the same point
refer to different physical entities and therefore should not be analyzed jointly.
Tasks that require images, annotations, regions of interest, etc.,
SHOULD ensure that they are in the same coordinate system (same name and location within the Zarr hierarchy, with identical axes)
or can be transformed to the same coordinate system before doing analysis.
See the [example below](#spec:example:coordinate_transformation_scale).

(axes-md)=
#### "axes" metadata

(object-axis)=
:::{table} Object: Axis

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `name` | MUST | string, non-empty | Used to identify the axis. |
| `type` | SHOULD | string | See below for axis types. |
| `discrete` | MAY | boolean, default `false` | Whether this axis should not be interpolated. |
| `unit` | SHOULD | string | See below for unit types. |
| `longName` | MAY | string | Description of an axis and its properties. |
| `orientation` | MAY | [Orientation](#object-orientation-anatomical) object | Used when an axis aligns with a canonical orientation of the sample. |

:::

`axes` describes the dimensions of a coordinate systems
and adds an interpretation to the samples along that dimension.

It is an array of objects,
where each object describes a dimension (axis) and:
- MUST contain the field `name` that gives the name for this dimension.
  The value MUST be a non-empty string.
- SHOULD contain the field `type`.
  It SHOULD be one of the strings `array`, `space`, `time`, `channel`, `coordinate`, or `displacement`
  but MAY take other string values for custom axis types that are not part of this specification yet.
- MAY contain the field `discrete`.
  The value MUST be a boolean,
  and is `true` if the axis represents a discrete dimension (see below for details).
- SHOULD contain the field `unit` to specify the physical unit of this dimension.
  The value SHOULD be one of the following strings,
  which are valid units according to UDUNITS-2.
    - Units for `space` axes: 'angstrom', 'attometer', 'centimeter', 'decimeter', 'exameter', 'femtometer', 'foot', 'gigameter', 'hectometer', 'inch', 'kilometer', 'megameter', 'meter', 'micrometer', 'mile', 'millimeter', 'nanometer', 'parsec', 'petameter', 'picometer', 'terameter', 'yard', 'yoctometer', 'yottameter', 'zeptometer', 'zettameter'
    - Units for `time` axes: 'attosecond', 'centisecond', 'day', 'decisecond', 'exasecond', 'femtosecond', 'gigasecond', 'hectosecond', 'hour', 'kilosecond', 'megasecond', 'microsecond', 'millisecond', 'minute', 'nanosecond', 'petasecond', 'picosecond', 'second', 'terasecond', 'yoctosecond', 'yottasecond', 'zeptosecond', 'zettasecond'
- MAY contain the field `longName`.
  The value MUST be a string,
  and can provide a longer name or description of an axis and its properties.
- MAY contain an "orientation" field, itself containing a "type" and a
  "value". Currently, "type" may only be "anatomical", and "value" may
  only be one from the list given in [list of possible anatomical
  orientation values](spec:orientation-values). A specific orientation value or
  its inverse MUST NOT appear more than once in a given coordinate system.

The values in the `name` fields MUST be unique within the same coordinate system.
The "axes" array MUST contain at least one object.

(spec:orientation-values)=
```{note}

(object-orientation-anatomical)=
:::{table} Orientation variant: Anatomical

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `type` | MUST | `"anatomical"` | Discriminator for the Anatomical variant. |
| `orientation` | MUST | [Anatomical Orientation](#enum-anatomicalorientation) enum | Known orientation type. |

:::

When a spatial axis is aligned with a specific orientation, this can be
indicated with the "orientation" field, which must have "type"
"anatomical" (with further types to be added to the specification or as
extensions in the future), and one of the values detailed below:

(enum-anatomicalorientation)=
:::{table} Enum: AnatomicalOrientation

| value | description |
| ----- | ----------- |
| `"left-to-right"` | Common for bipeds and quadrupeds. |
| `"right-to-left"` | Common for bipeds and quadrupeds. |
| `"proximal-to-distal"` | Common for bipeds and quadrupeds. |
| `"distal-to-proximal"` | Common for bipeds and quadrupeds. |
| `"anterior-to-posterior"` | Primarily for bipeds (humans); front-to-back. |
| `"posterior-to-anterior"` | Primarily for bipeds (humans); back-to-front. |
| `"inferior-to-superior"` | Primarily for bipeds (humans); feet-to-head. |
| `"superior-to-inferior"` | Primarily for bipeds (humans); head-to-feet. |
| `"dorsal-to-palmar"` | Primarily for bipeds (humans); back of hand to palm. |
| `"palmar-to-dorsal"` | Primarily for bipeds (humans); palm to back of hand. |
| `"dorsal-to-plantar"` | Primarily for bipeds (humans); top of foot to sole. |
| `"plantar-to-dorsal"` | Primarily for bipeds (humans); sole to top of foot. |
| `"rostral-to-caudal"` | Primarily for quadrupeds; nose/beak-to-tail, especially for nervous system. |
| `"caudal-to-rostral"` | Primarily for quadrupeds; tail-to-nose/beak, especially for nervous system. |
| `"cranial-to-caudal"` | Primarily for quadrupeds; head-to-tail. |
| `"caudal-to-cranial"` | Primarily for quadrupeds; tail-to-head. |
| `"dorsal-to-ventral"` | Primarily for quadrupeds; back/top-to-belly/bottom. |
| `"ventral-to-dorsal"` | Primarily for quadrupeds; belly/bottom-to-back/top. |
| `"superficial-to-deep"` | For layered and polarized tissues (subject-local); outer surface to inner depth, e.g. skin, gut, cortex. |
| `"deep-to-superficial"` | For layered and polarized tissues (subject-local); inner depth to outer surface. |
| `"apical-to-basal"` | For layered and polarized tissues (subject-local); apical to basal surface, e.g. epithelial layers, polarized cells. |
| `"basal-to-apical"` | For layered and polarized tissues (subject-local); basal to apical surface. |
| `"apex-to-base"` | For layered and polarized tissues (subject-local); tip to broad base, e.g. heart, lungs. |
| `"base-to-apex"` | For layered and polarized tissues (subject-local); broad base to tip. |

:::

```

Arrays are inherently discrete (see Array coordinate systems, below)
but are often used to store discrete samples of a continuous variable.
The continuous values "in between" discrete samples can be retrieved using an *interpolation* method.
If an axis is continuous (`"discrete" : false`), it indicates that interpolation is well-defined.
Axes representing `space` and `time` are usually continuous.
Similarly, joint interpolation across axes is well-defined only for axes of the same `type`.
In contrast, discrete axes (`"discrete" : true`) may be indexed only by integers.
Axes representing a channel, coordinate, or displacement are usually discrete.

```{note}
The most common methods for interpolation are "nearest", "linear", "bspline-cubic", and "windowed sinc" (see {cite:t}`thevenaz2000image`, section 8).
Here, we refer to any method that obtains values at real-valued coordinates using discrete samples as an "interpolator".
As such, label images may be interpolated using "nearest" to obtain labels at points along the continuum.
```

#### Coordinate convention

**The pixel/voxel center is the origin of the continuous coordinate system.**

It is vital to consistently define relationship between the discrete/array and continuous/interpolated coordinate systems.
The following conventions apply in this specification:

- The discrete coordinate grid for a Zarr array of shape `[N₀, N₁, ..., Nₖ]`
  is defined as zero-based, with indices ranging from 0 to Nᵢ - 1 for each dimension i.
  For example, given an array with shape (2, 3),
  the discrete coordinate system for that array defines the following array of points:
  ```
  [
    [(0, 0), (0, 1), (0, 2)],
    [(1, 0), (1, 1), (1, 2)],
  ]
  ```
- A "pixel"/"voxel" is the continuous region (rectangle/box) that corresponds to a single sample in the discrete array,
  i.e., the area corresponding to nearest-neighbor (NN) interpolation of that sample.
- The center of a 2d pixel corresponding to the origin (0,0) in the discrete array
  is the origin of the continuous coordinate system (0.0, 0.0) (when the transformation is the identity).
- The continuous rectangle of the pixel is given
  by the half-open interval [-0.5, 0.5) x [-0.5, 0.5) (i.e., -0.5 is included, +0.5 is excluded).

For a more formal and in-depth definition,
see chapter 4 and figure 4.1 of the [ITK Software Guide](https://itk.org/ItkSoftwareGuide.pdf).

(bf2raw)=
### "bioformats2raw.layout" metadata (transitional)


[=Transitional=] `bioformats2raw.layout` metadata identifies a group which implicitly describes a series of images.
The need for the collection stems from the common "multi-image file" scenario in microscopy.
Parsers like Bio-Formats define a strict, stable ordering of the images in a single container that can be used to refer to them by other tools.

In order to capture that information within an OME-Zarr dataset, `bioformats2raw` internally introduced a wrapping layer.
The bioformats2raw layout has been added to v0.4 as a transitional specification to specify filesets that already exist in the wild.
An upcoming NGFF specification will replace this layout with explicit metadata.

(bf2raw-layout)=
#### Layout


Typical Zarr layout produced by running `bioformats2raw` on a fileset that contains more than one image (series > 1):

```text
series.ome.zarr               # One converted fileset from bioformats2raw
    ├── zarr.json             # Contains "bioformats2raw.layout" metadata
    ├── OME                   # Special group for containing OME metadata
    │   ├── zarr.json         # Contains "series" metadata
    │   └── METADATA.ome.xml  # OME-XML file stored within the Zarr fileset
    ├── 0                     # First image in the collection
    ├── 1                     # Second image in the collection
    └── ...
```

(bf2raw-attributes-md)=
#### bf2raw-attributes

The OME-Zarr Metadata in the top-level `zarr.json` file must contain the `bioformats2raw.layout` key:

```{literalinclude} examples/bf2raw/image.json
:language: json
```

If the top-level group represents a plate, the `bioformats2raw.layout` metadata will be present
but the `plate` key MUST also be present, takes precedence and parsing of such datasets should follow (see [plate metadata](#plate-md)).
It is not possible to mix collections of images with plates at present.

```{literalinclude} examples/bf2raw/plate.json
:language: json
```

The OME-Zarr Metadata in the `zarr.json` file within the OME group may contain the `series` key:

```{literalinclude} examples/ome/series-2.json
:language: json
```

(bf2raw-details)=
#### Details

Conforming groups:

- MUST have the value `3` for the `bioformats2raw.layout` key in their OME-Zarr Metadata in the `zarr.json` at the top of the hierarchy;
- SHOULD have OME metadata representing the entire collection of images in a file named `OME/METADATA.ome.xml` which:
  - MUST adhere to the OME-XML specification but
  - MUST use `<MetadataOnly/>` elements as opposed to `<BinData/>`, `<BinaryOnly/>` or `<TiffData/>`;
  - MAY make use of the [minimum specification](https://docs.openmicroscopy.org/ome-model/6.2.2/specifications/minimum.html).

Additionally, the logic for finding the Zarr group for each image follows the following logic:

- If `plate` metadata is present, images MUST be located at the defined location.
  - Matching `series` metadata (as described next) SHOULD be provided for tools that are unaware of the `plate` specification.
- If the `OME` Zarr group exists, it:
  - MAY contain a `series` attribute. If so:
    - `series` MUST be an array of string objects, each of which is a path to an image group.
    - The order of the paths MUST match the order of the `Image` elements in `OME/METADATA.ome.xml` if provided.
- If the `series` attribute does not exist and no `plate` is present:
  - separate `multiscales` images MUST be stored in consecutively numbered groups starting from 0 (i.e. `0/`, `1/`, `2/`, `3/`, ...).
- Every `multiscales` group MUST represent exactly one OME-XML `Image` in the same order as either the series index or the group numbers.
Conforming readers:

- SHOULD make users aware of the presence of more than one image (i.e. SHOULD NOT default to only opening the first image);
- MAY use the `series` attribute in the `OME` group to determine a list of valid groups to display;
- MAY choose to show all images within the collection or offer the user a choice of images, as with <dfn export="true"><abbr title="High-content screening">HCS</abbr></dfn> plates;
- MAY ignore other groups or arrays under the root of the hierarchy.

(coord-trafo-md)=
### "coordinateTransformations" metadata

`coordinateTransformations` describe the mapping between two coordinate systems (defined by [`coordinateSystems`](#coordinate-systems-md)).
For example, to map an array's discrete coordinate system to its corresponding physical coordinates.
Coordinate transforms are in the "forward" direction.
This means they represent functions from *points* in the input space to *points* in the output space
(see [example below](#spec:example:coordinate_transformation_scale)).

A transform is a JSON object with the following fields:

(object-coordinatetransformation)=
:::{table} Object: CoordinateTransformation

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `name` | MAY | string | A unique name for this transformation. |
| `input` | MUST unless part of a wrapper transform | [CoordinateSystemReference](#object-coordinatesystemreference) object | The input coordinate system for this transformation. |
| `output` | MUST unless part of a wrapper transform | [CoordinateSystemReference](#object-coordinatesystemreference) object | The output coordinate system for this transformation. |
| `type` | MUST | string | Discriminator for CoordinateTransformation variants. |
| ... | MAY | any | Additional fields are strictly determined by the `type` discriminator. |

:::

The following transformations are supported:

(transform-type-md)=
| Type | Fields | Description |
|------|--------|-------------|
| [`identity`](#identity-md) | | The identity transformation is the do-nothing transformation and is typically not explicitly defined. |
| [`mapAxis`](#mapaxis-md) | `"mapAxis":List[number]` | an axis permutation as a transpose array of integer indices that refer to the ordering of the axes in the respective coordinate system. |
| [`projectAxis`](#projectAxis-md) | `"droppedInputs":List[number]`<br>`"createdOutputs":List[number]` | Map coordinates from an input coordinate system to an output coordinate system with a different dimensionality. |
| [`translation`](#translation-md) | <br>`"translation":List[number]` | Translation vector, stored either as an array of numbers (`"translation"`) or as a Zarr array at a location in this container (`path`). |
| [`scale`](#scale-md) | <br>`"scale":List[number]` | Scale vector, stored either as an array of numbers (`scale`) or as a Zarr array at a location in this container (`path`). |
| [`affine`](#affine-md) | one of:<br>`"affine":List[List[number]]`,<br>`"path":str` | 2D affine transformation matrix stored either with JSON (`affine`) or as a Zarr array at a location in this container (`path`). |
| [`rotation`](#rotation-md) | one of:<br>`"rotation":List[List[number]]`,<br>`"path":str` | 2D rotation transformation matrix stored as an array stored either with json (`rotation`) or as a Zarr array at a location in this container (`path`).|
| [`sequence`](#sequence-md) | `"transformations":List[Transformation]` | sequence of transformations. Applying the sequence applies the composition of all transforms in the list, in order. |
| [`displacements`](#coordinates-displacements-md) | `"path":str` <br> `"interpolation":str` | Displacement field transformation located at `path`. |
| [`coordinates`](#coordinates-displacements-md) | `"path":str` <br> `"interpolation":str` | Coordinate field transformation located at `path`. |
| [`bijection`](#bijection-md) | `"forward":Transformation`<br>`"inverse":Transformation` | An invertible transformation providing an explicit forward transformation and its inverse. |
| [`byDimension`](#bydimension-md) | `"transformations":List[Transformation]`.<br>Transformations in the array MUST have<br>`"inputAxes": List[number]`, <br> and `"outputAxes": List[number]` | A high dimensional transformation using lower dimensional transformations on subsets of dimensions. |

The parameter values (e.g., `scale` for a [scale transformation](#scale-md)) MUST be compatible with input and output space dimensionality (see details).

The `input` and `output` fields are objects structured as follows:

(object-coordinatesystemreference)=
:::{table} Object: CoordinateSystemReference

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `name` | MAY | string | The name of the coordinate system. Required context-dependent ([see details](#coord-trafo-constraints)). |
| `path` | MAY | string | The path to a zarr group, if the coordinate system is defined in a different Zarr group. Required context-dependent ([see details](#coord-trafo-constraints)). |

:::

Implementations SHOULD prefer to store transformations as a sequence of less expressive transformations where possible
(e.g., sequence[translation, rotation], instead of affine transformation with translation/rotation).

Conforming readers:

- MUST parse `identity`, `scale`, `translation` transformations, as well as `sequence`s of them;
- SHOULD parse `mapAxis`, `affine`, `rotation` transformations, as well as `byDimension`s of all transforms supported by the reader;
- SHOULD display an informative warning if encountering transformations that cannot be parsed or displayed by a consumer;
- SHOULD be able to apply transformations to points;
- SHOULD be able to apply transformations to images;

(coord-trafo-constraints)=
**Constraints**

Coordinate transformations can be stored in multiple places to reflect different use cases.
Depending on which, different constraints apply to the transformations, as described below:

- **Inside `multiscales > datasets`**: `coordinateTransformations` herein MUST
  - be restricted to a single `scale`, `identity` or `sequence` of a scale followed by a translation transformation.
  - in the `input` object provide `path` and omit `name`.
  - in the `output` object provide `name` and omit `path`.
  For more information, see [multiscales section below](#multiscales-md).

- **Inside `multiscales > coordinateTransformations`**: Additional transformations for single multiscale images MAY be stored here.
  - One of `input` or `output` MUST reference the "[intrinsic](#spec:hint:multiscales-intrinsic-coordinate-system)" coordinate system by `name` (`path` MAY be omitted or null).
  - The other MUST reference a named coordinate system in the same multiscales group (by `name`, `path` MAY be omitted or null), or in a child [labels](#labels-md) group (by `name` and `path`).
  - When referencing a child labels group, the transformation MUST be [`identity`](#identity-md), [`scale`](#scale-md), or [`translation`](#translation-md).

- **Inside `scene > coordinateTransformations`**: Transformations between two or more multiscales can be expressed here.
  - Both `input` and `output` MUST specify a coordinate system `name`.
  - `path` is required when referencing a coordinate system in a multiscale image subgroup;
    it MAY be omitted or null when referencing a coordinate system defined in the scene's own `coordinateSystems`.


In any context, the values given for `name` and `path` provide an unambiguous reference to a named coordinate system.
If the `path` field is null or omitted, this is to be interpreted as referring to a named coordinate system in the same `zarr.json` file.

| Context | `input` | `output` |
|---------|---------|----------|
| **multiscales > datasets** | `{ "path": "<dataset_path>" }` | `{ "name": "physical" }`|
| **multiscales > coordinateTransformations** | `{ "name": "physical" }` | `{ "name": "output" }` <br> or <br> `{ "name": "physical", "path": "labels/labels_path" }` |
| **scene > coordinateTransformations** | `{ "name": "physical", "path": "path_to/imageA" }` | `{ "name": "physical", "path": "path_to/imageB" }` |

This separation of transformations (inside `multiscales > datasets`, under `multiscales > coordinateTransformations` and under `scene > coordinateTransformations`) provides flexibility for different use cases while still maintaining a level of rigidity for implementations.

#### Additional details

**Graph connectedness**: The coordinate systems defined in the [multiscales metadata](#multiscales-md)
and the [`scene` metadata](#scene-md) combined with the coordinate transformations form a transformations graph.
In this graph, coordinate systems represent nodes and coordinate transformations represent edges.
The graph MUST be connected (but need not be complete):
any two coordinate systems in the metadata MUST be linked by a path of one or more coordinate transformations
(i.e. a single transformation, or a chain through intermediate coordinate systems).
Non-invertible transformations count as connected even if traversal is not computable in both directions.

Coordinate transformations are functions of *points* in the input space to *points* in the output space.
We call this the "forward" direction.
Points are ordered lists of coordinates,
where a coordinate is the location/value of that point along its corresponding axis.
The indexes of axis dimensions correspond to indexes into transformation parameter arrays (see examples).

**Image rendering**: When rendering transformed images and interpolating,
implementations may need the "inverse" transformation - from the fixed
image's to the source image's coordinate system. This transformation may
not explicitly exist, but might require computing the inverse
(in closed form) of an explicitly specified forward transformation.

Inverse transformations used for image rendering may be specified
by specifying the inverse transform directly - with the `input` referring
to the fixed image's coordinate system and the `output` referring to
the source image's coordinate system.  If an operation is requested
that requires the inverse of a transformation that can not be inverted in
closed-form, implementations MAY estimate an inverse, or MAY output a warning
that the requested operation is unsupported.

:::{dropdown} Example

Implementations SHOULD be able to compute and apply the inverse of some coordinate
transformations when they are computable in closed-form (as the
[Transformation types](#trafo-types-md) section below indicates).
Implementations should be able to render the moving image into the fixed
image by computing the inverse of this transformation.

```json
{
  "type": "<a type that can be inverted in closed-form>",
  "input": {"name": "moving image"},
  "output": {"name": "fixed image"}
}
```

Software libraries that perform image registration often return the transformation
from fixed image coordinates to moving image coordinates, because this "inverse"
transformation is most often required when rendering the transformed moving image.
Implementations should be able to render the moving image into the fixed image by
applying this transformation directly.

```json
{
  "type": "<a type that can NOT be inverted in closed-form>",
  "input": {"name": "fixed image"},
  "output": {"name": "moving image"}
}
```

Implementations are not expected to be able to render the moving image
into the fixed image given this transformation. They may attempt
to do so by estimating the transformations' inverse if they choose to.

```json
{
  "type": "<a type that can NOT be inverted in closed-form>",
  "input": {"name": "moving image"},
  "output": {"name": "fixed image"}
}
```
:::

```{note}
Exact reproducibility of pixel values for images transformed and resampled by
the transformation types here may differ across implementation and is therefore
out of the scope of this specification.
```

**Transformations in array coordinate units**:
Some applications might prefer to define points, regions-of-interest or transformation parameters
in array coordinates (also referred to as pixel coordinates) rather than physical units.
Because transformations are agnostic to whether they operate on array or physical coordinates,
indicating that choice explicitly will be important for interoperability.
This can be expressed in the metadata in multiple ways, including:
- One can embed a transformation defined in array units into a `sequence` transformation
  that includes the appropriate scale transformation and its inverse to convert to physical units (see example below).
- One can define a unitless coordinate system and connect it to the "[intrinsic](#spec:hint:multiscales-intrinsic-coordinate-system)" coordinate system
  with a scale transformation that has the appropriate scale factors to convert to physical units.

:::{dropdown} Example: Embedded expression

In the context of [`scene`](#scene-md), one may want to express a transformation between two images in dimensionless units,
even though the coordinate systems of the two images are in physical units.
This can be achieved by embedding the transformation into a `sequence` transformation like this:

```json
{ "scene":
  {
    "type": "sequence",
    "input": {"name": "intrinsic", "path": "imageA"},
    "output": {"name": "intrinsic", "path": "imageB"},
    "transformations": [
      {
        "type": "scale",
        "scale": [2, 2],
      },
      {
        "type": "translation",
        "translation": [10, 20],
        "name": "translation in dimensionless units"
      },
      {
        "type": "scale",
        "scale": [0.5, 0.5],
      }
    ]
  }
}
```

This example assumes that the coordinate system named `"intrinsic"` in both referenced images is in physical units,
and is linked to the lowest resolution level (e.g., `s0`) of the multiscale image with a `scale` transformation that has the scale factors `[0.5, 0.5]`.
In this case, the first `scale` transformation in this example converts the input coordinates from physical to dimensionless units.
The `translation` transformation is applied in dimensionless units,
and finally the second `scale` transformation converts the coordinates back to physical units.
:::

:::{dropdown} Example: Unitless coordinate system

Alternatively, users may choose to define a unitless coordinate system and connect it to the "[intrinsic](#spec:hint:multiscales-intrinsic-coordinate-system)" coordinate system
with a scale transformation that has the appropriate scale factors to convert to physical units.
In the context of multiscales metadata, this could look like this:

```json
{
  "multiscales": [
    {
      "coordinateSystems": [
        {
          "name": "intrinsic",
          "axes": [
            {"name": "y", "type": "space", "unit": "micrometer"},
            {"name": "x", "type": "space", "unit": "micrometer"}
          ]
        },
        {
          "name": "array",
          "axes": [
            {"name": "y", "type": "space"},
            {"name": "x", "type": "space"}
          ]
        }
      ],
      "datasets": [
        {
          "path": "s0",
          "coordinateTransformations": [
            {
              "type": "scale",
              "scale": [0.5, 0.5],
              "input": {"path": "s0"},
              "output": {"name": "intrinsic"}
            }
          ]
        }
      ],
      "coordinateTransformations": [
        {
          "type": "scale",
          "scale": [2.0, 2.0],
          "input": {"name": "intrinsic"},
          "output": {"name": "array"}
        }
      ]
    }
  ]
}
```
In this case, the `scale` transformation under `coordinateTransformations`
defines the mapping from the "[intrinsic](#spec:hint:multiscales-intrinsic-coordinate-system)" coordinate system to the unitless "array" coordinate system.
Another transformation (e.g. in a `scene`) could then use the "array" coordinate system as an input or output to define transformations in array units.
:::

(matrix-trafo-md)=
#### Matrix transformations

Two transformation types ([affine](#affine-md) and [rotation](#rotation-md)) are parametrized by matrices.
Matrices are applied to column vectors that represent points in the input coordinate system.
The first and last axes in a coordinate system correspond to the top and bottom entries in the column vector, respectively.
Matrices are stored as two-dimensional arrays, either as json or in a Zarr array.
When stored as a 2D Zarr array, the first dimension indexes rows and the second dimension indexes columns
(e.g., an array of `"shape":[3,4]` has 3 rows and 4 columns).
When stored as a 2D json array, the inner array contains rows (e.g. `[[1,2,3], [4,5,6]]` has 2 rows and 3 columns).

(trafo-types-md)=
#### Transformation types

Input and output dimensionality may be determined by the coordinate system referred to by the `input` and `output` fields, respectively.
If the value of `input` is a path to an array, its shape gives the input dimension,
otherwise it is given by the length of `axes` for the coordinate system with the name of the `input`.
If the value of `output` is an array, its shape gives the output dimension,
otherwise it is given by the length of `axes` for the coordinate system with the name of the `output`.

(identity-md)=
##### identity

(object-coordinatetransformation-identity)=
:::{table} CoordinateTransformation variant: Identity

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `type` | MUST | `"identity"` | Discriminator for the Identity variant. |

:::

`identity` transformations map input coordinates to output coordinates without modification.
The position of the i-th axis of the output coordinate system
is set to the position of the ith axis of the input coordinate system.
`identity` transformations are invertible.

:::{dropdown} Example

```{literalinclude} examples/transformations/identity.json
:language: json
```

defines the function:

```
x = i
y = j
```

:::

(mapAxis-md)=
##### mapAxis

(object-coordinatetransformation-mapaxis)=
:::{table} CoordinateTransformation variant: MapAxis

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `type` | MUST | `"mapAxis"` | Discriminator for the MapAxis variant. |
| `mapAxis` | MUST | array of unsigned integer | New axis order, as indices into the old axis order. |

:::

`mapAxis` transformations describe axis permutations as a transpose vector of integers.
Transformations MUST include a `mapAxis` field
whose value is an array of integers that specifies the new ordering in terms of indices of the old order.
The length of the array MUST equal the number of dimensions in both the input and output coordinate systems.
Each integer in the array MUST be a valid zero-based index into the input coordinate system's axes
(i.e., between 0 and N-1 for an N-dimensional input).
Each index MUST appear exactly once in the array.
The value at position `i` in the array indicates which input axis becomes the `i`-th output axis.
`mapAxis` transforms are invertible.

**mapAxis**
: The axis permutation stored as a JSON array of integers.


:::{dropdown} Example 1

```{literalinclude} examples/transformations/mapAxis1.json
:language: json
```

The "equivalent to identity" transformation defines the function:

```
x = i
y = j
```

and the "permutation" transformation defines the function

```
x = j
y = i
```

:::

(projectAxis-md)=
##### projectAxis

(object-coordinatetransformation-projectaxis)=
:::{table} CoordinateTransformation variant: ProjectAxis

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `type` | MUST | `"projectAxis"` | Discriminator for the ProjectAxis variant. |
| `droppedInputs` | MAY | array of unsigned integer | Which indices of the _input_ axes are to be dropped. |
| `createdOutputs` | MAY | array of unsigned integer | Which indices of the _output_ axes are newly created. |

:::

`projectAxis` transformations project input coordinates from `N` dimensions to `M` dimensions
by adding or dropping dimensions at specified indices of the coordinate vector.

**createdOutputs**
: JSON array of integers that indicate the index of the output coordinate vector at which new dimensions are added.
  The value added to the coordinate vector defaults to zero.
  The values in the `createdOutputs` array MUST be unique.

**droppedInputs**
: JSON array of integers that indicate the index of the input coordinate vector at which dimensions are dropped.
  The values in the `droppedInputs` array MUST be unique.

:::{dropdown} Example: Adding multiple dimensions

In this example, the output coordinate system `out` contains two more axes (`c` and `z`)
than the input coordinate system `in`.
This is reflected by the following `projectAxis` transformation:

```{literalinclude} examples/transformations/projectAxis.json
:language: json
```

defines the function
```
c = 0
z = 0
y = i
x = j
```
:::

:::{dropdown} Example: Adding and dropping dimensions
In this example, the output coordinate system `out` contains one axes more (`z`) and one axis less (`c`)
than the input coordinate system `in`.
This is reflected by the following `projectAxis` transformation:

```{literalinclude} examples/transformations/projectAxis2.json
:language: json
```
which defines the function

```
z = 0
y = i
x = j
```
:::

```{hint}
`projectAxis` transformations are not invertible in general if a dimension is dropped.
If, however, the dropped dimension is of `"discrete": true` type,
the transformation MAY be applied along the dropped dimension by iterating over all possible values of the dropped dimension.
This is useful for example when projecting a 3D CYX image to a 2D YX image by dropping the channel-axis.
```


(translation-md)=
##### translation

(object-coordinatetransformation-translation)=
:::{table} CoordinateTransformation variant: Translation

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `type` | MUST | `"translation"` | Discriminator for the Translation variant. |
| `translation` | MUST | array of number | Values to add to the input coordinate. |

:::

`translation` transformations are special cases of affine transformations.
When possible, a translation transformation should be preferred to its equivalent affine.
Input and output dimensionality MUST be identical
and MUST equal the length of the `translation` array (N).
`translation` transformations are invertible.

**translation**
: The translation parameters stored as a JSON array of numbers.
The array MUST have length `N`.

:::{dropdown} Example

```{literalinclude} examples/transformations/translation.json
:language: json
```

defines the function:

```
x = i + 9
y = j - 1.42
```
:::

(scale-md)=
##### scale

(object-coordinatetransformation-scale)=
:::{table} CoordinateTransformation variant: Scale

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `type` | MUST | `"scale"` | Discriminator for the Scale variant. |
| `scale` | MUST | array of number | Values to multiply the input coordinate by. |

:::

`scale` transformations are special cases of affine transformations.
When possible, a scale transformation SHOULD be preferred to its equivalent affine.
Input and output dimensionality MUST be identical
and MUST equal the length of the `scale` array (N).
Values in the `scale` array SHOULD be non-zero;
in that case, `scale` transformations are invertible.

**scale**
: The scale parameters are stored as a JSON array of numbers.
The array MUST have length `N`.

(spec:example:coordinate_transformation_scale)=
:::{dropdown} Example 1
```{literalinclude} examples/transformations/scale.json
:language: json
```

defines the function:

```
x = 3.12 * i
y = 2 * j
```
i.e., the mapping from the first input axis to the first output axis is determined by the first scale parameter.

:::

:::{dropdown} Example 2

If the data contains discrete axes (e.g., channels),
these axes are typically not transformed, but must be represented in the scale parameters.

```{literalinclude} examples/transformations/scale_with_discrete.json
:language: json
```
:::

(affine-md)=
##### affine

(object-coordinatetransformation-affine)=
:::{table} CoordinateTransformation variant: Affine

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `type` | MUST | `"affine"` | Discriminator for the Affine variant. |
| `affine` | MUST if `path` is omitted | array of array of number | Rows of the upper part of an affine matrix. |
| `path` | MUST if `affine` is omitted | string | Path to a Zarr array containing the upper part of an affine matrix. |

:::

`affine`s are [matrix transformations](#matrix-trafo-md) from N-dimensional inputs to M-dimensional outputs.
They are represented as the upper `(M)x(N+1)` sub-matrix of a `(M+1)x(N+1)` matrix in [homogeneous
coordinates](https://en.wikipedia.org/wiki/Homogeneous_coordinates) (see examples).
This transformation type may be (but is not necessarily) invertible
when `N` equals `M`.
The matrix MUST be stored as a 2D array either as json or as a Zarr array.

**path**
: The path to a Zarr-array containing the affine parameters.
The array at this path MUST be 2D whose shape MUST be `(M)x(N+1)`.

**affine**
: The affine parameters stored in JSON.
The matrix MUST be stored as 2D nested array (an array of arrays of numbers)
where the outer array MUST be length `M` and the inner arrays MUST be length `N+1`.

:::{dropdown} Example 1
A 2D-2D example:

```{literalinclude} examples/transformations/affine2d2d.json
:language: json
```

defines the function:

```
y = 1*j + 2*i + 3
x = 4*j + 5*i + 6
```

it is equivalent to this matrix-vector multiplication in homogeneous coordinates:

```
[ 1 2 3 ][ j ]   [ y ]
[ 4 5 6 ][ i ] = [ x ]
[ 0 0 1 ][ 1 ]   [ 1 ]
```

where the last row `[0 0 1]` is omitted in the JSON representation.

:::

:::{dropdown} Example 2
An example with two dimensional inputs and three dimensional outputs.
The affine transformation adds a translation by 1 along the new z-axis.

Note that the order of the axes can in general be determined by the application or user.
These axes relate to the memory or on-disk order insofar as the last dimension is contiguous
when the zarr array is c-order (the default for zarr version 2, and the only option for zarr version 3).

```{literalinclude} examples/transformations/affine2d3d.json
:language: json
```

defines the function:

```
z = 0*i + 0*j + 1
y = 3*i + 4*j + 2
x = 6*i + 7*j + 5

```

it is equivalent to this matrix-vector multiplication in homogeneous coordinates:

```
[ 1 0 0 ][ 1 ]   [ z ]
[ 2 3 4 ][ i ] = [ y ]
[ 5 6 7 ][ j ]   [ x ]
[ 0 0 1 ]        [ 1 ]
```

where the last row `[0 0 1]` is omitted in the JSON representation.
:::

:::{dropdown} Example 3

If the image data contains discrete axes (e.g., channels),
these axes are typically not transformed, but must be represented in the transformation matrix.

```{literalinclude} examples/transformations/affine2d2d_with_channel.json
:language: json
```
:::

(rotation-md)=
##### rotation

(object-coordinatetransformation-rotation)=
:::{table} CoordinateTransformation variant: Rotation

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `type` | MUST | `"affine"` | Discriminator for the Affine variant. |
| `rotation` | MUST if `path` is omitted | array of array of number | Rows of a rotation matrix. |
| `path` | MUST if `rotation` is omitted | string | Path to a Zarr array containing a rotation matrix matrix. |

:::

`rotation`s are [matrix transformations](#matrix-trafo-md) that are special cases of affine transformations.
When possible, a rotation transformation SHOULD be used instead of an equivalent affine.
Input and output dimensionality (N) MUST be identical.
Rotations are stored as `NxN` matrices, see below,
and MUST have determinant equal to one, with orthonormal rows and columns.
The matrix MUST be stored as a 2D array either as json or in a Zarr array.
`rotation` transformations are invertible.

**path**
: The path to an array containing the rotation parameters.
The array at this path MUST be 2D whose shape MUST be `N x N`.

**rotation**
: The parameters stored in JSON.
The matrix MUST be stored as a 2D nested array (an array of arrays of numbers) where the outer array MUST be length `N`
and the inner arrays MUST be length `N`.

:::{dropdown} Example
A 2D example

```{literalinclude} examples/transformations/rotation.json
:language: json
```

defines the function:

```
x = 0*i - 1*j
y = 1*i + 0*j
```
:::

(sequence-md)=
##### sequence

(object-coordinatetransformation-sequence)=
:::{table} CoordinateTransformation variant: Sequence

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `type` | MUST | `"sequence"` | Discriminator for the Sequence variant. |
| `transformations` | MUST | array of [CoordinateTransformation](#object-coordinatetransformation) | Transformations to apply in sequence; SHOULD omit `input`/`output` |

:::

A `sequence` transformation consists of an ordered array of coordinate transformations,
and is invertible if every coordinate transform in the array is invertible
(though could be invertible in other cases as well).
To apply a sequence transformation to a point in the input coordinate system,
apply the first transformation in the array of transformations.
Next, apply the second transformation to the result.
Repeat until every transformation has been applied.
The output of the last transformation is the result of the sequence.

**transformations**
: A non-empty array of transformations.

:::{note}

Considering transformations as functions of points,
if the array contains transformations `[f0, f1, f2]` in that order,
applying this sequence to point `x` is equivalent to:

```
f2(f1(f0(x)))
```

`f0` is applied first, `f1` is applied second, and `f2` is applied last.

:::

:::{dropdown} Example

This sequence:

```{literalinclude} examples/transformations/sequence.json
:language: json
```

describes the function

```
x = (i + 0.1) * 2
y = (j + 0.9) * 3
```

and is invertible.
:::

(coordinates-displacements-md)=
##### coordinates and displacements

`coordinates` and `displacements` transformations store a vector field of arbitrary sampling density in an ome-zarr [multiscale group](#multiscales-md),
defining a mapping from an input coordinate system to an output coordinate system.
The array contains either coordinates (absolute positions)
or displacements (relative shifts) for each point in the input space.

```{hint}
The `coordinates` and `displacements` transformations are not invertible in general,
but implementations MAY approximate their inverses.
```

(object-coordinatetransformation-coordinates)=
:::{table} CoordinateTransformation variant: Coordinates

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `type` | MUST | `"coordinates"` | Discriminator for the Coordinates variant. |
| `path` | MUST | string | Path to the coordinate Zarr array. |
| `interpolation` | MAY | string | Type of interpolation used between coordinate values. |

:::

(object-coordinatetransformation-displacements)=
:::{table} CoordinateTransformation variant: Displacements

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `type` | MUST | `"displacements"` | Discriminator for the Displacements variant. |
| `path` | MUST | string | Path to the displacement Zarr array. |
| `interpolation` | MAY | string | Type of interpolation used between displacement values. |

:::

**Array Structure**

The array containing the coordinates or displacements MUST:
- be a regular grid of vectors.
  The vectors are stored in an array, the coordinates of which can be mapped
  to the corresponding coordinates in the input coordinate system via a coordinate transformation (see details below).
- have one dimension corresponding to every axis of the input coordinate system
- have one additional dimension to hold components of the vector (either coordinates or displacements)
- specify `"type": "displacement"` or `"type": "coordinate"` depending on the type of transformation and
 `"discrete": true` in the multiscale image's [axes metadata](#axes-md)
 for the dimension corresponding to the coordinate or displacement vector.
- only be used to represent transformations between coordinate systems that are defined in smooth, regularly sampled coordinate arrays.

Metadata for these coordinate transforms have the following fields:

**path**
:  The location of the coordinate multiscale group in this (or another) container.

**interpolation**
:   The interpolation attributes MAY be provided.
    Its value indicates the interpolation to use if transforming points not on the array's discrete grid.

    The interpolation methods listed in this specification document refer to the methods described in {cite:t}`thevenaz2000image` and are not exhaustive.
    - `nearest` for nearest neighbor interpolation (see {cite:t}`thevenaz2000image`, section 8.1),
    - `linear` for linear interpolation (default, see {cite:t}`thevenaz2000image`, section 8.2),
    - `bspline-cubic` for cubic interpolation (see {cite:t}`thevenaz2000image`, section 8.3 on "cubic B-splines").

    Consumers SHOULD clearly communicate to users if a different interpolation method is used.

```{hint}
The `interpolation` field refers to the method that is used to interpolate the `coordinate` or `displacement` array,
*not* the method used to interpolate the image when applying the transformation to an image.
The `interpolation` field, if provided, is not normative in the sense that usage of a different method is invalid under the spec.
Implementations may prefer to use faster methods for rendering (i.e., `linear` or `nearest`) but this may lead to pathological cases:
- If `nearest` interpolation is used for a `coordinates` transformation,
  the transformed image collapses into a single point at the nearest coordinate in the coordinate field.
- If `nearest` interpolation is used for a `displacements` transformation,
  the transformed image is piecewise constant with discontinuities at the boundaries between nearest neighbor regions.

While choosing the specified interpolation methods can help to avoid these pathologies,
implementations of the specified interpolation methods may still differ in their results.
An exact reproducibility of pixel values for images transformed and resampled by this transformation is therefore out of the scope of this specification.
```

**Constraints**

The multiscale group at `path` MUST satisfy:
  - **Dimensionality**: If the input coordinate system has `N` axes, the multiscale image at location `path` MUST have `N+1` dimensions.
  - **Vector dimension length**:
    - For `coordinates` transformations, the length of the array along the `coordinate` dimension (last axis) MUST equal `M`,
      the number of axes in the output coordinate system.
    - For `displacements` transformations, the length of the array along the `displacement` dimension (last axis) MUST equal `N`,
      the number of axes in the input (and output) coordinate system. `displacements` require `M=N`.
    - The axis ordering of the displacements/coordinates array MUST satisfy the constraints of [multiscale image groups](#multiscales-md). In that array, the array dimension corresponding to the coordinate/displacement axis MUST be inserted after a time axis (if present) and before the spatial axes and MUST not coincide with a channel or custom axis in the input coordinate system. The axis MUST specify ``type: "displacement"`` or ``type: "coordinate"`` in the multiscale image's [axes metadata](#axes-md).
  - **Vector component mapping**: The `i`th value of the array along the `coordinate` or `displacement` axis refers to the `i`th output axis.

```{hint}
Applying the transformation to a point `x` in physical coordinates in the input coordinate system amounts to following the following steps:
1. The displacement vector field contains a mapping from its array coordinate system into the coordinate system,
  which coincides with the input coordinate system of the transformation.
  Hence, the coordinates of the input point `x` need to be mapped into the array coordinate system of the vector field to look up the corresponding vector in the array.
  The inverse of the transformation found in the vector field's metadata under `coordinateTransformations`
  is used to map the input point `x` into the corresponding array coordinate `x_a`.
2. Look up the vector in the array corresponding to that point's coordinates in the array's coordinate system.
3. If the point (`x_a`) does not correspond to a discrete point in the `coordinate` or `displacement` array,
   interpolate the vector field to obtain a vector for the input point.
4. Treat the result either as
   - an absolute position (`coordinates`) or
   - a displacement to add to the input point `x` (`displacements`).
```

:::{dropdown} Example: 2D displacement transformation

In this example, a `displacements` transformation is defined between two 2D coordinate systems, `physical` and `output`.
The transformation references a displacement vector field located at `coordinateTransformations/displacementField`.

```{literalinclude} examples/transformations/displacements/multiscales.json
:language: json
```

This multiscales (containing the vector field) MUST have three dimensions,
i.e., `x` and `y` as mandated by the input coordinate system and an additional dimension `c` to hold the x- and y-displacements.
The metadata for the multiscale group at location `coordinateTransformations/displacementField` would look as follows:

```{literalinclude} examples/transformations/displacements/displacement_field.json
:language: json
```

Indexing into this array using c-order, for indices `i` and `j`, the y- and x-displacements would be given by:

```
displacement = displacementField[:][i][j]
y_displacement = displacement[0]
x_displacement = displacement[1]
```

I.e. the y-displacement is first, because the y-axis is the first element of the input and output coordinate systems.

**Looking up vectors in the displacement field**

| Point type | Input Point `x` (physical) | Array Coordinate `x_a` | Vector (displacement) | Type |
| --- | --- | --- | --- | --- |
| Data point | (0.0, 0.0) | (0, 0) | (1.0, 2.0) | Discrete point in array |
| Data point | (2.0, 0.0) | (1, 0) | (0.5, 1.2) | Discrete point in array |
| Queried point | (2.0, 0.0) | (1, 0) | (0.5, 1.2) | No interpolation needed |
| Queried point | (1.0, 0.0) | (0.5, 0) | (0.75, 1.6) | Interpolated from neighbors |

This table illustrates how an input point `x` in the input coordinate system is first mapped to array coordinates `x_a`,
using the inverse transformation of the scale transformation in the metadata of the displacement field's multiscale group.
If `x_a` corresponds to a discrete point in the displacement array, the vector is looked up directly.
Otherwise, the vector field is interpolated to obtain a displacement value for that point.

:::

(byDimension-md)=
##### byDimension

(object-coordinatetransformation-bydimension)=
:::{table} CoordinateTransformation variant: ByDimension

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `type` | MUST | `"byDimension"` | Discriminator for the ByDimension variant. |
| `transformations` | MUST | array of [SubTransformation](#object-subtransformation) | Transformations to apply to subsets of coordinate axes. |

:::

(object-subtransformation)=
:::{table} Object: SubTransformation

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `inputAxes` | MUST | array of unsigned integer | Which axes of the input coordinate this subtransformation applies to. |
| `outputAxes` | MUST | array of unsigned integer | Which axes of the output coordinate this subtransformation produces. |
| `transformation` | MUST | [CoordinateTransformation](#object-coordinatetransformation) object | Transformation to apply; SHOULD omit `input`/`output`. |

:::

`byDimension` transformations build a high dimensional transformation
using lower dimensional transformations on subsets of dimensions.

**transformations**
: MUST be an array of objects where each object MUST contain
  the fields `inputAxes`, `outputAxes` and `transformation`.
  The values of `inputAxes` and `outputAxes` are arrays of integers.
  The integer values in these arrays correspond to the axis indices in the `byDimension`'s or its parent's
  `input` and `output` coordinate systems, respectively.
  The value of `transformation` is a valid transformation object.
  Every axis index in the parent byDimension's `output` coordinate system
  MUST appear in exactly one child transformation's `outputAxes` array.
  The `inputAxes` and `outputAxes` arrays of each item
  MUST have the same length as that transformation's parameter arrays.

:::{dropdown} Example 1

A valid `byDimension` transformation:

```{literalinclude} examples/transformations/byDimension1.json
:language: json
```
:::

:::{dropdown} Example 2

Another valid `byDimension` transformation:

```{literalinclude} examples/transformations/byDimension2.json
:language: json
```
:::

:::{dropdown} Example 3

This is an **invalid** `byDimension` transform:

```{literalinclude} examples/transformations/byDimensionInvalid1.json
:language: json
```

It is invalid because the `outputAxes` arrays of both transformations refer to the index of an axis that doesn't exist.
The coordinate system has two axes (indices `0` and `1`), but the transformations refers to index `2`.

:::

:::{dropdown} Example 4

Another **invalid** `byDimension` transform:

```{literalinclude} examples/transformations/byDimensionInvalid2.json
:language: json
```

This transformation is invalid because the output axis `[1]` appears in more than one transformation in the `transformations` array.
:::

(bijection-md)=
##### bijection

(object-coordinatetransformation-bijection)=
:::{table} CoordinateTransformation variant: Bijection

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `type` | MUST | `"bijection"` | Discriminator for the Bijection variant. |
| `forward` | MUST | [CoordinateTransformation](#object-coordinatetransformation) object | Transformation to apply in the forward direction; SHOULD omit `input`/`output`. |
| `inverse` | MUST | [CoordinateTransformation](#object-coordinatetransformation) object | Transformation to apply in the inverse direction; SHOULD omit `input`/`output`. |

:::

A bijection transformation is an invertible transformation in
which both the `forward` and `inverse` transformations are explicitly defined.
Each direction SHOULD be a transformation type that is not closed-form invertible.
Its input and output spaces MUST have equal dimension.
The input and output dimensions for the both the forward and inverse transformations
MUST match bijection's input and output space dimensions.

`input` and `output` fields MAY be omitted for the `forward` and `inverse` transformations,
in which case the `forward` transformation's `input` and `output` are understood to match the bijection's,
and the `inverse` transformation's `input` (`output`) matches the bijection's `output` (`input`),
see the example below.

Practically, non-invertible transformations have finite extents,
so bijection transforms should only be expected to be correct / consistent for points that fall within those extents.
It may not be correct for any point of appropriate dimensionality.

**forward**
: The forward transformation.

**inverse**
: The inverse transformation.

:::{dropdown} Example

```{literalinclude} examples/transformations/bijection.json
:language: json
```

the input and output of the `forward` and `inverse` transformations are understood to be:

```{literalinclude} examples/transformations/bijection_verbose.json
:language: json
```
:::

(multiscales-md)=
### "multiscales" metadata

Metadata about an image can be found under the `multiscales` key in the group-level OME-Zarr Metadata.
Here, "image" refers to data stored in a Zarr Array representing image,
volumetric, time lapse, or similar data. It MAY be stored in multiple
resolutions.

`multiscales` contains an array of objects where each entry describes a multiscale image.
Each object provides the following fields:

(object-multiscale)=
:::{table} Object: Multiscale

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `coordinateSystems` | MUST | array of [CoordinateSystem](#object-coordinatesystem) | Coordinate systems for this multiscale. |
| `datasets` | MUST | array of [Dataset](#object-dataset) | Metadata about arrays storing individual resolution levels. |
| `coordinateTransformations` | MAY | array of [CoordinateTransformation](#object-coordinatetransformation) | Transformations applied to all resolution levels. |
| `name` | MAY | string | Name of the multiscale image. |
| `type` | MAY | string | Name of the downsampling method used to generate lower scales. |
| `metadata` | MAY | object | Additional metadata about the downscaling method. |

:::

(object-dataset)=
:::{table} Object: Dataset

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `path` | MUST | string | Path to the Zarr array containing image data for this scale level. |
| `coordinateTransformations` | MUST | [CoordinateTransformation](#object-coordinatetransformation) | Transformation from the image voxel indices to a known coordinate system. |

:::

**`coordinateSystems`**
: The `coordinateSystems` field is a JSON array containing [coordinate system metadata](#coordinate-systems-md)
  The following conditions apply to all coordinate systems inside multiscales metadata:

1. *If* a dataset contains exactly 2 spatial dimensions, those dimensions
   SHOULD be named 'y' and 'x', except where rule 4 applies.
2. *If* a dataset contains exactly 3 spatial dimensions, those dimensions
   SHOULD be named 'z', 'y', and 'x', except where rule 4 applies.
3. *If* a dataset contains exactly 1 time dimension, it should be named 't'.
4. When image data axes map straightforwardly to axes with common names in
   the relevant field of practice, those axes SHOULD be named according to
   such conventions. For example, spatial frequency axes resulting from a
   Fourier transformation of 'z', 'y', and 'x' SHOULD be named 'w', 'v', and
   'u', respectively. Similarly, a temporal frequency axis resulting from
   a Fourier transformation of the 't' axis SHOULD be named 'w' or 'ω'.
5. Axis names MUST NOT be repeated within a dataset, and SHOULD NOT be
   different only by upper/lower-case. For example, the same dataset SHOULD
   NOT have both an 'X' and an 'x' axis.

  The following additional conditions apply to the "[intrinsic](#spec:hint:multiscales-intrinsic-coordinate-system)" coordinate system,
  i.e. the coordinate system named in the `output` of the `coordinateTransformations` under `datasets`:

1. The length of the axes MUST be equal to the dimensionality of the Zarr
   arrays storing the image data (see `datasets:path`).
2. The order of the axes MUST match their ordering within the data if
   applicable. For example, if the axes are ordered as "DZYX", where 'D' is a
   field of displacement vectors, then the vectors must be ordered as "ZYX"
   within the array.

(spec:hint:multiscales-intrinsic-coordinate-system)=
```{hint}

[Multiscale images](#multiscales-md) have an "intrinsic" coordinate system.
It will be a representation of the image in its **native physical coordinate system** and
can be used for viewing and processing unless a use case dictates otherwise.
In terms of metadata, the coordinate system referred to as the "intrinsic" coordinate system in this document,
is the coordinate system that is referenced by all multiscale coordinate transformations under `datasets` as their `output`.
```

**`datasets`**
: The `datasets` field is a JSON array of objects describing the arrays storing the individual resolution levels.
  The following constraints apply:
  - Each object in `datasets` MUST contain the field `path`,
    whose value is a string containing the path to the Zarr array for this resolution relative to the current Zarr group.
  - The `path`s MUST be ordered from largest (i.e. highest resolution) to smallest.
  - Every Zarr array referred to by a `path` MUST have the same number of dimensions and datatype.
  - The number of dimensions and order MUST correspond to number and order of `axes`.

  Each object in `datasets` MUST contain the field `coordinateTransformations`,
  whose value is an array of objects that define a transformation
  that maps Zarr array coordinates for this resolution level to the "[intrinsic](#spec:hint:multiscales-intrinsic-coordinate-system)" coordinate system.
  The transformation is defined according to [transformations metadata](#trafo-types-md).
  * **Input**: The transformation MUST take as `input` points in the array coordinate system
    corresponding to dataset's `path` field.
    - The `input` object MUST specify a `path` field matching the `path` field of the dataset.
    - The `name` field under `input` SHOULD be omitted.
    - Implementations SHOULD always treat the dataset's `path` field as if it were equal to the value of `path` under `input`.
    - The `output` of the transformation MUST be the "[intrinsic](#spec:hint:multiscales-intrinsic-coordinate-system)" coordinate system.
    - The `name` field of `output` MUST be the `name` of a coordinate system.
    - It MUST be the same value for every resolution level in a single multiscales
    - The `path` field of `output` SHOULD be omitted.

  The coordinate system referenced by all `output` fields of the coordinate transformations (the "[intrinsic](#spec:hint:multiscales-intrinsic-coordinate-system)" coordinate system)
  will be a representation of the image in its native physical coordinate system.
  It should be used for viewing and processing unless a use case dictates otherwise.

  The transformation MUST be one of the following:

  * A single scale or identity transformation
  * A sequence transformation containing one scale and one translation transformation.

  ```{note}
  These transformations are expected to consistently align the datasets across all scales in the intrinsic coordinate system.
  For the most common downsampling methods such as classical binning,
  translations should be (pixel-size-at-resolution-N - pixel-size-at-resolution-0) / 2 for correct multi-scale alignment.
  ```

  In these cases, the scale transformation specifies the pixel size in physical units or time duration.
  If scaling information is not available or applicable for one of the axes,
  the value MUST express the scaling factor between the current resolution
  and the first resolution for the given axis,
  defaulting to 1.0 if there is no downsampling along the axis.
  This is strongly recommended
  so that the "[intrinsic](#spec:hint:multiscales-intrinsic-coordinate-system)" coordinate system of the image avoids more complex transformations.

**`coordinateTransformations`**
: If applications require additional transformations,
  each `multiscales` object MAY contain the field `coordinateTransformations`,
  describing transformations that are applied to all resolution levels in the same manner.
  The following constraints apply:
  - One of `input` or `output` MUST reference the "[intrinsic](#spec:hint:multiscales-intrinsic-coordinate-system)" coordinate system by `name` (`path` MAY be omitted or null).
  - The other of `input` or `output` MUST reference either:
    - A named coordinate system in the same multiscales group (by `name`, `path` MAY be omitted or null), or
    - A named coordinate system in a child [labels](#labels-md) group (by `name` and `path`).
  - When referencing a coordinate system in a child labels group, the transformation MUST be one of [`identity`](#identity-md), [`scale`](#scale-md), or [`translation`](#translation-md).

:::{dropdown} Example: Additional coordinate transformation

In the case a `coordinateTransformation` under `multiscales > coordinateTransformations` is used to link
to a coordinate system in a child labels group, the respective metadata would look like this:

```json

{
  "coordinateTransformations": [
    {
      "type": "identity",
      "input": { "name": "intrinsic" },
      "output": { "name": "intrinsic", "path": "labels/label_image"}
    }
  ]
}
```
In this example, a multiscales group containing labels is located at `labels/label_image` relative to the current multiscales group.
:::

**`name`**
: Each `multiscales` object SHOULD contain the field `name`.

**`type`**
: Each `multiscales` object SHOULD contain the field `type`,
  which gives the type of downscaling method used to generate the multiscale image pyramid.

**`metadata`**
: Each `multiscales` object SHOULD contain the field `metadata`,
  which contains a object with additional information about the downscaling method.


:::{dropdown} Example: Complete multiscales metadata

A complete example of json-file for a 5D (TCZYX) multiscales with 3 resolution levels could look like this:
```{literalinclude} examples/multiscales/multiscales_example.json
:language: json
```
:::

If only one multiscale is provided, use it.
Otherwise, the user can choose by name,
using the first multiscale as a fallback:

```python
datasets = []
for named in multiscales:
    if named["name"] == "3D":
        datasets = [x["path"] for x in named["datasets"]]
        break
if not datasets:
    # Use the first by default. Or perhaps choose based on chunk size.
    datasets = [x["path"] for x in multiscales[0]["datasets"]]
```

(omero-md)=
### "omero" metadata (transitional)

Information specific to the channels of an image and how to render it
can be found under the `omero` key in the group-level metadata (i.e., under `"ome" > "omero"`):

```json
"id": 1,                              // ID in OMERO
"name": "example.tif",                // Name as shown in the UI
"channels": [                         // Array matching the c dimension size
    {
        "active": true,
        "color": "0000FF",
        "inverted": false,
        "label": "LaminB1",
        "window": {
            "end": 1500,
            "max": 65535,
            "min": 0,
            "start": 0
        }
    }
],
"rdefs": {
    "defaultT": 0,                    // First timepoint to show the user
    "defaultZ": 118,                  // First Z section to show the user
    "model": "color"                  // "color" or "greyscale"
}
```

The `omero` metadata is optional, but if present it MUST contain the field `channels`,
which is an array of objects describing the channels of the image.
The `channels` array length SHOULD correspond to the size of the respective channels axis, if present.
Each object in `channels` is optional and MAY contain the following fields:

- `color` (string) String of 6 hexadecimal digits specifying the color of the channel in RGB format.
- `label` (string) Channel name.
- `active` (boolean) Indicates whether the channel should be displayed.
- `window` (dictionary) Values describing the windowing of the channel.
  If provided, `start` and `end` values MUST be specified.
  All values can be floating-point numbers, but will likely be integers for integer pixel types.
  - `min` (float) Default setting for lower bound for values of `start` field.
    MAY be used by viewers as the lower range of channel sliders.
  - `max` (float) Default setting for upper bound for values of `end` field.
    MAY be used by viewers as the upper range of channel sliders.
  - `start` (float) Start of the rendering window.
  - `end` (float) End of the rendering window.
- `inverted` (boolean) If true, the rendering of darkest to brightest pixels should be inverted.

(labels-md)=
### "labels" metadata

In OME-Zarr, Zarr arrays representing pixel-annotation data are stored in a group called `labels`.
Some applications--notably image segmentation--produce a new image that is in the same coordinate system as a corresponding multiscale image
(usually having the same dimensions and coordinate transformations).
This new image is composed of integer values corresponding to certain labels with custom meanings.
For example, pixels take the value 1 or 0 if the corresponding pixel in the original image represents cellular space or intercellular space, respectively.
Such an image is referred to in this specification as a "label image".

The `labels` group is nested within an image group,
at the same level of the Zarr hierarchy as the resolution levels for the original image.
The following requirements for the parent image group apply:
- This image group MUST implement the [multiscales](#multiscales-md) specification.
- The image group MAY contain an additional coordinate transformation
  that links its "[intrinsic](#spec:hint:multiscales-intrinsic-coordinate-system)" coordinate system to the "[intrinsic](#spec:hint:multiscales-intrinsic-coordinate-system)" coordinate system of each label image in the `labels` group.
  If no such transformation is provided, the "[intrinsic](#spec:hint:multiscales-intrinsic-coordinate-system)" coordinate system of the image group is usually understood to be the same as the "[intrinsic](#spec:hint:multiscales-intrinsic-coordinate-system)" coordinate system of each label image in the `labels` group.
- This transformation, if specified, MUST be one of [`identity`](#identity-md), ['scale'](#scale-md), a ['translation'](#translation-md)
  or a ['sequence'](#sequence-md) of a scale and a translation transformation.

The `labels` group is not itself an image; it contains images.
The pixels of the label images MUST be integer data types,
i.e. one of [`uint8`, `int8`, `uint16`, `int16`, `uint32`, `int32`, `uint64`, `int64`].
Intermediate groups between `labels` and the images within it are allowed,
but these MUST NOT contain metadata.
Names of the images in the `labels` group are arbitrary.

The OME-Zarr Metadata in the `zarr.json` file associated with the `labels` group MUST contain a JSON object with the key `labels`,
whose value is a JSON array of paths to the labeled multiscale image(s).
All label images SHOULD be listed within this metadata file.

The `zarr.json` file for the label image MUST implement the multiscales specification.
Within the `multiscales` object, the JSON array associated with the `datasets` key MUST have the same number of entries (scale levels) as the original unlabeled image.

(object-imagelabel)=
:::{table} Object: ImageLabel

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `colors` | SHOULD | array of [LabelColor](#object-labelcolor) | Color information associated with each label value. |
| `properties` | MAY | array of [LabelProperties](#object-labelproperties) | Arbitrary properties associated with each label value. |
| `source` | MAY | [Source](#object-source) | Information about the "raw" image labelled by this label image. |

:::

In addition to the `multiscales` key, the OME-Zarr Metadata in this image-level `zarr.json` file SHOULD contain another key, `image-label`,
whose value is also a JSON object.
The `image-label` object stores information about the display colors, source image,
and optionally, further arbitrary properties of the label image.
That `image-label` object SHOULD contain a `colors` key,
whose value MUST be a JSON array describing color information for the unique label values.

(object-labelcolor)=
:::{table} Object: LabelColor

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `label-value` | MUST | integer | Value of the label. |
| `rgba` | MAY | array of 4 integers in `[0,256)` | Red, green, blue, alpha (opacity) values as unsigned 8-bit integers. |
| ... | MAY | any | Additional keys are allowed. |

:::

Conforming readers SHOULD display labels using the colors specified by the `colors` JSON array, as follows.
This array contains one JSON object for each unique custom label.
Each of these objects MUST contain the `label-value` key, whose value MUST be the integer corresponding to a particular label.
In addition to the `label-value` key, the objects in this array MAY contain an `rgba` key
whose value MUST be an array of four integers between 0 and 255, inclusive.
These integers represent the `uint8` values of red, green, and blue that comprise the final color to be displayed at the pixels with this label.
The fourth integer in the `rgba` array represents alpha, or the opacity of the color.
Additional keys under `colors` are allowed.

Next, the `image-label` object MAY contain the following keys: a `properties` key, and a `source` key.

(object-labelproperties)=
:::{table} Object: LabelProperties

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `label-value` | MUST | integer | Value of the label. |
| ... | MAY | any | Additional keys are allowed. |

:::

Like the `colors` key, the value of the `properties` key MUST be an array of JSON objects describing the set of unique possible pixel values.
Each object in the `properties` array MUST contain the `label-value` key,
whose value again MUST be an integer specifying the pixel value for that label.
Additionally, an arbitrary number of key-value pairs MAY be present for each label value,
denoting arbitrary metadata associated with that label.
Label-value objects within the `properties` array do not need to have the same keys.

(object-source)=
:::{table} Object: Source

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `image` | MAY | string, default `"../.."` | Path to the OME-Zarr node containing the "raw" multiscale image. |

:::

The value of the `source` key MUST be a JSON object containing information about the original image from which the label image derives.
This object MAY include a key `image`, whose value MUST be a string specifying the relative path to a Zarr image group.
The default value is `../../` since most labeled images are stored in a "labels" group that is nested within the original image group.

:::{dropdown} Example: Reference to label image

This is an example of multiscales metadata for an image group that contains a `labels` group under the path `labels/` that contains one label image under the subgroup `cell_segmentation`:
```
image.zarr                # Multiscale image group
│
├── zarr.json             # Multiscale metadata, which MAY contain a coordinate transformation
│                         # linking the "intrinsic" coordinate system of the image to the
│                         # "intrinsic" coordinate system of the label image in the `labels` group.
│
├── s0                    # Mulitscale level 0
│   ...                   # which is a folder containing chunk files which compose the array.
│
└── labels
    │
    ├── zarr.json         # Subgroup containing `labels` metadata.
    │
    └── cell_segmentation # Instance of a label image
        │
        ├── zarr.json     # Multiscales metadata with extra `label-image` field describing display information and source image.
        ├── s0
        ...
```
In the `zarr.json` under the image.zarr group, an explicit `identity` transform indicates that
the coordinate system named `"physical"` in the multiscales metadata of the original image is the same as
the coordinate system named `"physical"` in the multiscales metadata of the label image:

```{literalinclude} examples/multiscales/multiscales_reference_to_label.json
:language: json
```

The `zarr.json` under the `labels` group contains a JSON object with the key `labels`, for example:

```json
{
  "attributes": {
    "ome": {
      "version": "0.9.dev2",
      "labels": [
        "cell_segmentation"
      ]
    }
  }
}
```

In the `zarr.json` under the `cell_segmentation` multiscales image group,
a coordinate system named `"physical"` serves as the "[intrinsic](#spec:hint:multiscales-intrinsic-coordinate-system)" coordinate system for the label image.
The `image-label` field contains information about the source image and display colors for the label image,
i.e., a label image in which 0s and 1s represent intercellular and cellular space, respectively:

```{literalinclude} examples/label/colors_properties.json
:language: json
```

In this case, the pixels consisting of a 0 in the Zarr array will be displayed as 50% blue and 50% opacity.
Pixels with a 1 in the Zarr array, which correspond to cellular space, will be displayed as 50% green and 50% opacity.
:::


(plate-md)=
### "plate" metadata

(object-plate)=
:::{table} Object: Plate

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `acquisitions` | MAY | array of [Acquisition](#object-acquisition) | Acquisitions for a given plate to which wells can refer. |
| `columns` | MUST | array of [Column](#object-column) | Details about the plate columns. |
| `rows` | MUST | array of [Row](#object-row) | Details about the plate rows. |
| `field_count` | SHOULD | unsigned integer | Maximum fields of view across all wells. |
| `name` | SHOULD | string | Name of the plate. |
| `wells` | MUST | array of [PlateWell](#object-platewell) | Details about the plate wells. |

:::

For high-content screening datasets,
the plate layout can be found under the custom attributes of the plate group under the `plate` key in the group-level metadata.

(object-acquisition)=
:::{table} Object: Acquisition

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `id` | MUST | unsigned integer | Unique within the plate, to which wells can refer. |
| `name` | SHOULD | string | Name of the acquisition. |
| `maximumfieldcount` | SHOULD | unsigned integer | Maximum number of fields of view for the acquisition. |
| `description` | MAY | string | Free-text details about the acquisition. |
| `starttime` | MAY | integer | Epoch timestamp specifying the start of the acquisition. |
| `endtime` | MAY | integer | Epoch timestamp specifying the end of the acquisition. |

:::

The `plate` object MAY contain an `acquisitions` key
whose value MUST be an array of JSON objects defining the acquisitions for a given plate to which wells can refer to.
Each acquisition object MUST contain an `id` key
whose value MUST be an unique integer identifier greater than or equal to 0 within the context of the plate
to which fields of view can refer to (see [well metadata](#well-md)).
Each acquisition object SHOULD contain a `name` key whose value MUST be a string
identifying the name of the acquisition.
Each acquisition object SHOULD contain a `maximumfieldcount` key
whose value MUST be a positive integer indicating the maximum number of fields of view for the acquisition.
Each acquisition object MAY contain a `description` key
whose value MUST be a string specifying a description for the acquisition.
Each acquisition object MAY contain a `starttime` and/or `endtime` key
whose values MUST be integer epoch timestamps specifying the start and/or end timestamp of the acquisition.

(object-column)=
:::{table} Object: Column

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `name` | MUST | string | Column name. |

:::

The `plate` object MUST contain a `columns` key
whose value MUST be an array of JSON objects defining the columns of the plate.
Each column object defines the properties of the column at the index of the object in the array.
Each column in the physical plate MUST be defined,
even if no wells in the column are defined.
Each column object MUST contain a `name` key whose value is a string specifying the column name.
The `name` MUST contain only alphanumeric characters,
MUST be case-sensitive,
and MUST NOT be a duplicate of any other `name` in the `columns` array.
Care SHOULD be taken to avoid collisions on case-insensitive filesystems
(e.g. avoid using both `Aa` and `aA`).

The `plate` object SHOULD contain a `field_count` key
whose value MUST be a positive integer defining the maximum number of fields per view across all wells.

The `plate` object SHOULD contain a `name` key
whose value MUST be a string defining the name of the plate.

(object-row)=
:::{table} Object: Row

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `name` | MUST | string | Row name. |

:::

The `plate` object MUST contain a `rows` key
whose value MUST be an array of JSON objects defining the rows of the plate.
Each row object defines the properties of the row at the index of the object in the array.
Each row in the physical plate MUST be defined,
even if no wells in the row are defined.
Each defined row MUST contain a `name` key whose value MUST be a string defining the row name.
The `name` MUST contain only alphanumeric characters,
MUST be case-sensitive,
and MUST NOT be a duplicate of any other `name` in the `rows` array.
Care SHOULD be taken to avoid collisions on case-insensitive filesystems
(e.g. avoid using both `Aa` and `aA`).

(object-platewell)=
:::{table} Object: PlateWell

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `path` | MUST | string | Path to the Zarr group of the well as `"rowName/columnName"`. |
| `rowIndex` | MUST | unsigned integer | Index into the plate's `rows` array. |
| `columnIndex` | MUST | unsigned integer | Index into the plate's `columns` array. |

:::

The `plate` object MUST contain a `wells` key
whose value MUST be a list of JSON objects defining the wells of the plate.
Each well object MUST contain a `path` key
whose value MUST be a string specifying the path to the well subgroup.
The `path` MUST consist of a `name` in the `rows` array,
a file separator (`/`),
and a `name` from the `columns` array,
in that order.
The `path` MUST NOT contain additional leading or trailing directories.
Each well object MUST contain both a `rowIndex` key
whose value MUST be an integer identifying the index into the `rows` array,
and a `columnIndex` key
whose value MUST be an integer identifying the index into the `columns` array.
`rowIndex` and `columnIndex` MUST be 0-based.
The `rowIndex`, `columnIndex`, and `path` MUST all refer to the same row/column pair.

:::{dropdown} Example
For example the following JSON object defines a plate with two acquisitions and 6 wells (2 rows and 3 columns),
containing up to 2 fields of view per acquisition.

```{literalinclude} examples/plate/plate_6wells.json
:language: json
```

The following JSON object defines a sparse plate with one acquisition and 2 wells in a 96 well plate,
containing one field of view per acquisition.

```{literalinclude} examples/plate/plate_2wells.json
:language: json
```
:::

(well-md)=
### "well" metadata

For high-content screening datasets,
the metadata about all fields of views under a given well can be found under the `well` key in the attributes of the well group.

(object-well)=
:::{table} Object: Well

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `images` | MUST | array of [FieldOfView](#object-fieldofview) | Fields of view of the well. |

:::

(object-fieldofview)=
:::{table} Object: FieldOfView

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `path` | MUST | string | Path to the Zarr group of the field of view. |
| `acquisition` | MUST if more than one acquisition is defined by the plate | unsigned integer | ID of an acquisition defined in the plate. |

:::

The `well` object MUST contain an `images` key
whose value MUST be an array of JSON objects specifying all fields of views for a given well.
Each image object MUST contain a `path` key
whose value MUST be a string specifying the path to the field of view.
The `path` MUST be case-sensitive, and MUST NOT be a duplicate of any other `path` in the `images` list.
The `path` MUST follow [Zarr node name naming conventions](https://github.com/zarr-developers/zarr-specs/blob/main/docs/v3/core/index.rst#node-names) including the recommended limitations of characters to ensure consistency across different storage systems and programming languages.
Specifically: The `path` MUST NOT consist only of periods (like `.` or `..`) or start with the reserved prefix `__`;
The `path` MUST NOT be an empty string and MUST NOT contain `/` characters;
The `path` MUST only use characters in the sets `a-z`, `A-Z`, `0-9`, `-`, `_`, `.`.
If multiple acquisitions were performed in the plate,
it MUST contain an `acquisition` key whose value MUST be an integer identifying the acquisition
which MUST match one of the acquisition JSON objects defined in the [plate metadata](#plate-md).

:::{dropdown} Example
For example the following JSON object defines a well with four fields of view.
The first two fields of view were part of the first acquisition
while the last two fields of view were part of the second acquisition.

```{literalinclude} examples/well/well_4fields.json
:language: json
```

The following JSON object defines a well with two fields of view in a plate with four acquisitions.
The first field is part of the first acquisition, and the second field is part of the last acquisition.

```{literalinclude} examples/well/well_2fields.json
:language: json
```
:::

(scene-md)=
### "scene" metadata

For images that share a spatial relationship,
the `scene` metadata layout can be used to describe the relationship between images.

(object-scene)=
:::{table} Object: Scene

| key | requirement | type | description |
| --- | ----------- | ---- | ----------- |
| `coordinateTransformations` | MUST | array of [CoordinateTransformation](#object-coordinatetransformation) | Transformations between coordinate systems. |
| `coordinateSystems` | MAY | array of [CoordinateSystem](#object-coordinatesystem) | Coordinate systems applicable to multiple images. |

:::

The `scene` object MUST contain the field `coordinateTransformations`,
whose value MUST be an array of valid [transformations](#trafo-types-md).
It MAY contain the field `coordinateSystems`,
whose values MUST be an array of valid [coordinate systems](#coordinate-systems-md).

If used inside `scene` metadata, the `input` and `output` fields of `coordinateTransformations` MUST contain a json object,
which MUST contain the field `name` and MAY contain the field `path`.

**name**
  Refers to the name of a `coordinateSystem` either in the multiscale image subgroup specified by the path,
  or within the `scene` object itself.

**path**
  Refers to the path of a multiscale image subgroup in the Zarr hierarchy.

If `name` refers to a coordinate system in the `scene` object,
the `path` value MAY be omitted or null.
If `name` refers to a coordinate system in the multiscale image subgroup specified by `path`,
both `path` and `name` MUST be provided.

:::{dropdown} Example 1: Multiview fusion
Two instruments simultaneously image the same sample from two different angles,
and the 3D data from both instruments are calibrated to "micrometer" units.
An analysis of sample A requires measurements from images taken from both instruments at certain points in space.
Suppose a region of interest (ROI) is determined from the image obtained from instrument 2,
but quantification from that region is needed for instrument 1.
Since measurements were collected at different angles,
a measurement by instrument 1 at the point with image array coordinates (x,y,z)
may not correspond to the measurement at the same array coordinates in instrument 2
(i.e., it may not be the same physical location in the sample).
To analyze both images together, they must be transformed to a common coordinate system.

The set of coordinate transformations encodes relationships between coordinate systems,
specifically, how to convert points from one coordinate system to another.
Implementations can apply the coordinate transform to images or points
in coordinate system "sampleA_instrument2" to bring them into the "sampleA_instrument1" coordinate system.
In this case, image data within the ROI defined in image2 should be transformed to the "sampleA_image1" coordinate system,
then used for quantification with the instrument 1 image.

The `coordinateTransformations` in the "scene" metadata would contain the following data.
The transformation parameters are stored in a separate Zarr-group
under `coordinateTransformations/sampleA_instrument2-to-instrument1` as shown above.

```json
"scene": {
  "coordinateTransformations": [
    {
      "type": "affine",
      "path": "coordinateTransformations/sampleA_instrument2-to-instrument1",
      "input": {
        "path": "sampleA_instrument2",
        "name": "physical_instrument2"
      },
      "output": {
        "path": "sampleA_instrument1",
        "name": "physical_instrument1"
      }
    }
  ]
}
```

And the image at the path `sampleA_instrument1` would have the following as coordinate system:

```json
"coordinateSystems": [
  {
    "name": "physical_instrument1",
    "axes": [
      {"name": "z", "type": "space", "unit": "micrometer"},
      {"name": "y", "type": "space", "unit": "micrometer"},
      {"name": "x", "type": "space", "unit": "micrometer"}
    ]
  },
]
```

The image at path `sampleA_instrument2` would have this as coordinate system:

```json
"coordinateSystems": [
  {
    "name": "physical_instrument2",
    "axes": [
      {"name": "z", "type": "space", "unit": "micrometer"},
      {"name": "y", "type": "space", "unit": "micrometer"},
      {"name": "x", "type": "space", "unit": "micrometer"}
    ]
  }
],
```
:::

:::{dropdown} Example 2: Multi-hop transformations
Consider three instruments with strongly differing optical resolutions acquriring images of the same sample.
The fields of view (FOV) of all instruments may differ by orders of magnitude.
In this case, the FOV of instrument 1 (low-resolution) may entirely contain the FOVs of the other modalities. However, the alignment of instrument 3 with instrument 1 may be hard due to the lack of common landmark features.
In such a case, it may be easier to align instrument 2 (medium-resolution) with instrument 1, and then instrument 3 with instrument 2.

In this case, the "scene" metadata would contain the following coordinate transformations:

```jsonc
"scene": {
  "coordinateTransformations": [
    {
      "type": "affine",
      "input": {
        "path": "instrument1",
        "name": "physical"
      },
      "output": {
        "path": "instrument2",
        "name": "physical"
      },
      "affine": [ [ ... ], [ ... ], [ ... ]]  // 4x3 matrix stored in json
    },
    {
      "type": "affine",
      "input": {
        "path": "instrument3",
        "name": "physical"
      },
      "output": {
        "path": "instrument2",
        "name": "physical"
      },
      "affine": [ [ ... ], [ ... ], [ ... ] ]  // 4x3 matrix stored in json
    }
  ]
}
```
Both transformations (from instrument1 to instrument2, and from instrument3 to instrument2) refer to the "physical" coordinate systems of the respective images,
which are defined in the `multiscales` attributes of the respective image groups.
A transformation from instrument3 to instrument1 can be obtained
by composing the two transformations above.
:::

```{hint} Which coordinate system to display?
When reading [`scene`](#scene-md) metadata,
some applications may want to choose a coordinate system as a default reference,
e.g. for immediate display.
If they do so, it is RECOMMENDED that the scene's first entry under the `coordinateSystems` field is used as the default, if present.
 Likewise, when writing scene metadata, if there is a coordinate system that acts as a common reference for other coordinate systems within the scene or its child multiscales, it is RECOMMENDED that this coordinate system be stored as the first coordinateSystems entry in the scene.

If no coordinate system is defined therein, but only in the respective linked multiscale groups,
viewers may want to expose a choice for the user to select a coordinate system for display when opening the dataset for the first time.



```

(naming-style)=
## Specification naming style

Multi-word keys in this specification should use the `camelCase` style.
NB: some parts of the specification don't obey this convention as they were added before this was adopted,
but they should be updated in due course.

(implementations-md)=
## Implementations

See [Tools](https://ngff.openmicroscopy.org/tools/index.html).

## License

This specification is derived from the [Community Specification Template](https://www.w3.org/People/Schepers/unoffical_template.html) provided by W3C,
under [the following terms](https://www.w3.org/copyright/software-license-2023/):

> By obtaining and/or copying this work, you (the licensee) agree that you have read, understood, and will comply with the following terms and conditions:
> Permission to copy, modify, and distribute this work, with or without modification, for any purpose and without fee or royalty is hereby granted, provided that you include the following on ALL copies of the work or portions thereof, including modifications:
>
> The full text of this NOTICE in a location viewable to users of the redistributed or derivative work.
> Any pre-existing intellectual property disclaimers, notices, or terms and conditions. If none exist, the W3C Software and Document Short Notice should be included.
> Notice of any changes or modifications, through a copyright statement on the new code or document such as:
> "This document includes material copied from or derived from Community Specification Template. Copyright &copy; 2025 W3C&reg; (MIT, ERCIM, Keio, Beihang)."


### Notice of Modifications:
This specification includes material copied from or derived from the Community Specification Template.
Copyright &copy; 2025 W3C&reg; (MIT, ERCIM, Keio, Beihang).

## Other resources

```{toctree}
:maxdepth: 1

examples/index
schemas/index
```
