For people who just want to upload a package, `JamfPackageUploader.py` can be run as a post-processor, e.g.:

    autopkg run FoldingAtHome.pkg --post com.github.grahampugh.jamf-upload.processors/JamfPackageUploader

The processor could also be added to an override, or a new `-pkg-upload.jamf` recipe could be made, with the `.pkg` recipe as its parent. 

> Please do not use the `.jss` suffix for a package-upload-only recipe if you publish it, as that would confuse the recipe with recipes that use JSSImporter. I suggest `-pkg-only.jamf.recipe`.

The package at `pkg_path` will be uploaded to Jamf Pro if a package of the same name is not already on the server. If no `pkg_path` is supplied, `JamfPackageUploader` will check if the file at `pathname` ends with `.pkg` and will use this package. This has the potential, in certain circumstances, to run the `.download` recipe directly:

    autopkg run AdoptOpenJDK11_Signed.download --post com.github.grahampugh.jamf-upload.processors/JamfPackageUploader --key pkg_path="%pathname%"

> Note that you don't have control over the package name if you upload a package directly from a `.download` recipe. You can override the `pkg_name` key in the command line, but there is no way to populate the `version` key into the `pkg_name` key by this method. If no version is provided in a `.download` recipe I recommend that you use or create a `.pkg` recipe to achieve this.

