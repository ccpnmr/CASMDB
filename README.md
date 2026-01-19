# CASMDB [1.0]

## Overview
The CASMDB is a derived database designed to provide abstracted NMR spectra data of metabolite standards, for the purpose of generating simulated spectra to aid in metabolomics profiling. Entries in the CASMDB are in human-readable and expandable NEF files.

## Downloading the Database
External users can retrieve the database by cloning this repository. Links to this repository are also available on the CCPN website: https://ccpn.ac.uk/software/analysismetabolomics/

## Using the Database
The CASMDB was initially built for use in the CcpNmr AnalysisMetabolomics program, which contains an intuitive API for reading, writing and utilising the data in the CASMDB. Graphical tutorials can be found at: https://ccpn.ac.uk/support/tutorials/. 

Alternatively, the NEF is based on STAR format and can be read by STAR file parsers. For use outside of CcpNmr Analysis, we recommend the official the PyNMRSTAR package: https://github.com/bmrb-io/PyNMRSTAR.

## Referencing the Database
The CASMDB paper is currently undergoing peer-review and awaiting publication. DOI to be included here in due course.

## Adding new compounds to the database or improving entries
External users are encouraged to augment CASMDB, as the NEF framework used to store the database is fully defined for the preparation of new metabolite entries.
In order to maintain robustness, the CASMDB changes will be versioned, the workflow to update the database is as follows:

1. Make a clone of the repository [you can do this online or using git clients].
2. Make changes either manually or using the CCPN tools.
3. Upload to a local version on your own [freely available] github account.
4. Make a pull request and log an issue describing what you are providing.
5. We will then review the request and once satifsfied with the content, we will integrate it.

## Licensing
The CASMDB is licensed under the creative commons license. We plan to reintegrate data with the HMDB, BMRB and GISSMO libraries, so please note that their terms of use must also be acceptable to you when you upload data.

## Acknowledgements
MH was supported by the MRC ccpn grant MR/V000950/1 at the University of Leicester. 
