# JamfUploader

JamfUploader is a name given to a set of [AutoPkg](https://github.com/autopkg/autopkg) Processors designed to interact with the Jamf Pro APIs. Most of these processors are concerned with uploading things to a Jamf Pro Server. This includes:

Packages
Categories
Computer Groups
Scripts
Extension Attributes
Policies (and their icons)
Patch Policies
Dock Items
Accounts
There are some additional processors.

This repo contains the sourcecode of the JamfUploader processors. Identical copies of the processors are hosted in the [autopkg/grahampugh-recipes](https://github.com/autopkg/grahampugh-recipes) repo, in the [JamfUploaderProcessors](https://github.com/autopkg/grahampugh-recipes/tree/main/JamfUploaderProcessors) folder).

### JamfUploader processors

Please go to [JamfUploader AutoPkg Processors](https://github.com/grahampugh/jamf-upload/wiki/JamfUploader-AutoPkg-Processors)

### jamf-upload.sh

Please go to [jamf-upload.sh](https://github.com/grahampugh/jamf-upload/wiki/jamf-upload.sh).

---

## Additional Resources

### Jamf API Tool

Please go to [Jamf API Tool](https://github.com/grahampugh/jamf-upload/wiki/Jamf-API-Tool)

### Standalone upload scripts

Please go to [Standalone Scripts](https://github.com/grahampugh/jamf-upload/wiki/Standalone-Scripts).

The standalone scripts require a python 3 installation.

**Note: the standalone `jamf_X_uploader.py` scripts are no longer maintained.**  
Please see instructions for using the AutoPkg processors as standalone scripts by using the `jamf-upload.sh` wrapper script, below. This will give equivalent functionality to the standalone scripts, without me having to maintain the standalone scripts in addition to the AutoPkg processors.
