We discuss software infrastructure for acquisition of MRI data in the c-VEDA project.

## Workflow summary

Acquisition centres send a single imaging dataset per subject. A dataset shall be uploaded as a ZIP file containing folders, each folder containing a single sequence in the form of anonymized DICOM files. Detailed instructions for operators are collected in a _Standard Operating Procedure_ (SOP) document.

## MRI sequences

Acquisition centres will run the following MRI sequences during a single neuroimaging session:

|   | Sequence                                      | Folder name |
|---|:----------------------------------------------|:------------|
| 1 | Scout image                                   | —           |
| 2 | Site specific calibration scans, if necessary | —           |
| 3 | 3D T1 weighted volume                         | *T1w*       |
| 4 | Resting state fMRI                            | *rest*      |
| 5 | B0 mapping, if available                      | *B0_map*    |
| 6 | DTI                                           | *dwi*       |
| 7 | DTI - reversed                                | *dwi_rev*   |
| 8 | 2D fast FLAIR                                 | *FLAIR*     |
| 9 | 2D T2 weighted                                | *T2w*       |

DICOM files from the imaging sessions are packed in a ZIP file. The structure of the ZIP file shall be as follows:

    120003456789.zip
    ├── T1w
    ├── rest
    ├── B0_map
    ├── dwi
    ├── dwi_rev
    ├── FLAIR
    └── T2w

## Anoymization

Acquisition centres use [DicomEditor](http://mircwiki.rsna.org/index.php?title=DicomEditor) to anonymize neuroimaging data. Data sent to the databank identify subjects by their _PSC1_ code only. The databank team expect minimal information in specific DICOM tags, depending on the acquisition site:

| ID | Acquisition centre                   | DICOM tag for PSC1 code         | DICOM tag for series             |
|----|:-------------------------------------|---------------------------------|----------------------------------|
| 12 | [CHANDIGARH](http://pgimer.edu.in/)  | (0010,0020) _Patient ID_        | (0008,103E) _Series Description_ |
| 15 | [MYSURU](http://csihmh.com/)         | **(?)** (0040,0280) _Comments on the Performed Procedure Step_ | (0008,103E) _Series Description_ |
| 16 | [NIMHANS](http://www.nimhans.ac.in/) | (0010,4000) _Patient Comments_<br/>(0032, 4000) _Study Comments_ (single acquisition after RIS)<br/>(0010,0020) _Patient ID_ (without RIS) | (0008,103E) _Series Description_ |
