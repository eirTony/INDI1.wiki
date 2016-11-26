# INDI1 Wiki

## Heredity

### Overview

We will add a 'Heredity' mode as a new feature to INDI1 Search command capabilities.
Within a INDIbase, family members can be enrolled in 'PersonMode' and for the purposes of this
mode, a subject of interest is identified as well as 
the subject's ancestors, siblings, and descendants.

 - An ancestry report will divide pieces of the subject's face image 'pie' 
amongst the subject's direct ancestors.

 - A decendants report will demonstrate how much of each descendant's face image
comes from the subject.

 - A siblings report will demonstrate how much the siblings' common ancestors
face image contributes to each of their faces.

### Operation

#### Search Command

Like the other formal INDIface SDK1 search modes (Search, Authenticate, Similarity),
any needed parameters are loaded into the settings,
`Search/Command="Heridity"` is set.
When `Search/Status="Done"` or `="Error"` the command is finished.
The `Search/Results` entry will contain textual results 
and the directory pointed by `Search/OutputDir` will contain related images.

#### Settings

The following settings (with their default values) are specific to Heredity Mode Searches:

 - `minQuality=500`

 - `minConsistency=500`

 - `minConfidence=500`

 - `SubjectKey=0` is the enrolled PersonKey of the central subject

 - `AncestorKeyList=empty` is a list of enrolled `PersonKey`s of the subject's ancestors

 - `SiblingKeyList=empty` is a list of enrolled `PersonKey`s of the subject's siblings

 - `DescendantKeyList=empty` is a list of enrolled `PersonKey`s of the subject's descendants

 - `InputDir`: In conjunction with or in absence of enrolled faces for the subject, 
any files in the InputDir are considered as the subject's faces.

 - `OutputDir` where the engine will write relevant output images. [Structure TBD]
