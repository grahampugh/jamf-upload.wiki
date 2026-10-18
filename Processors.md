**For an introduction into JamfUploader, watch the 2021 JNUC presentation [Making package uploading and deployment easier with JamfUploader](https://www.youtube.com/watch?v=srz4U9RHliQ)** by Graham Pugh and Anthony Reimer.

## Using the processors

To use these processors, you need to add the `grahampugh-recipes` repo to your AutoPkg preferences:

    autopkg repo-add grahampugh-recipes

Or, if you want the bleeding-edge development versions, add the Jamf-upload repo:

    autopkg repo-add grahampugh/jamf-upload

Note that if you add both, the first one in the search hierarchy will win. So typically you'll want to ensure that the jamf-upload repo is higher up the list.

In a recipe in `plist` format, you call the processor as follows (in this example we are calling `JamfPackageUploader`):

```xml
<dict>
    <key>Processor</key>
    <string>com.github.grahampugh.jamf-upload.processors/JamfPackageUploader</string>
</dict>
```

In a recipe in `yaml` format, this would look like:

```yaml
Processor: com.github.grahampugh.jamf-upload.processors/JamfPackageUploader
```

### Jamf Account Credentials

See the [Credentials](https://github.com/grahampugh/jamf-upload/wiki/Credentials) page.

### Cloud Distribution Points

If you are using a Jamf Cloud Distribution Point, you do not need to provide any additional credentials. For customers using the Jamf Cloud Distribution Service (JCDS) that are already migrated to JCDS 2.0 (almost all customers should be migrated by now), you do not need to provide any additional options.

However, if you need to upload packages greater than 5.0 GB in size, it is recommended to set `jcds2_mode` to `true`. This can be provided on a recipe-by-recipe basis, at the command line, or by adding to the AutoPkg preferences file. Note that this requires the installation of the python `boto3` module. To do this, run the following command after installing AutoPkg:

    /usr/local/autopkg/python -m pip install boto3

If you are using an AWS S3 Cloud Distribution Point and are using at least Jamf Pro v11.5.0, you can also use the default mode. As an alternative, and for large packages, you can set `aws_cdp_mode` to `true`. To use this method, you must install and configure the [aws-cli tools](https://aws.amazon.com/cli/), supplying your AWS S3 Access Key ID, Secret Access Key and region. Also, supply the bucket name in the following variable:

- `S3_BUCKET_NAME`

If you have an Akamai or Rackspace Cloud Distribution Point, the default mode should work so long as you are running at least Jamf Pro v11.5.0. 

### FileShare Distribution Points

If you are using an SMB Fileshare Distribution Point, you should additionally provide the following keys:

- `SMB_URL` - this must be the full URL including share name, e.g. `smb://my.dp.server.com/JPShare`.
- `SMB_USERNAME`
- `SMB_PASSWORD`

For example:

    defaults write ~/Library/Preferences/com.github.autopkg.plist SMB_URL "smb://myjamfdp.com/JPShare"
    defaults write ~/Library/Preferences/com.github.autopkg.plist SMB_USERNAME jamfuser
    defaults write ~/Library/Preferences/com.github.autopkg.plist SMB_PASSWORD AVerySecretThing456

Note that local folders instead of SMB shares can be specified. Use the `SMB_URL` key but supply a `file` path instead, e.g. `file://path/to/my/repo`. You currently have to supply dummy values for `SMB_USERNAME` and `SMB_PASSWORD` - these will be ignored but are required.

### Advanced Settings for multiple distribution points

If you are using multiple File Share Distribution Points, you have two options for supplying the credentials.

In the AutoPkg prefs file, you can provide an array of dictionaries with the key name `SMB_SHARES`, containing `SMB_URL`, `SMB_USERNAME` and `SMB_PASSWORD` for each File Share Distribution Point, as shown below. The array can have as many entries as required:

```xml
	<key>SMB_SHARES</key>
	<array>
		<dict>
			<key>SMB_URL</key>
			<string>smb://my.dist.point/JamfShare</string>
			<key>SMB_USERNAME</key>
			<string>jamfadmin</string>
			<key>SMB_PASSWORD</key>
			<string>password</string>
		</dict>
		<dict>
			<key>SMB_URL</key>
			<string>smb://second.dist.point/JPShare</string>
			<key>SMB_USERNAME</key>
			<string>jamfadmin</string>
			<key>SMB_PASSWORD</key>
			<string>password2</string>
		</dict>
	</array>
```

Alternatively, you can supply keys directly in the form `SMB_URL`, `SMB_USERNAME`, `SMB_PASSWORD` for the first DP, `SMB2_URL`, `SMB2_USERNAME`, `SMB2_PASSWORD` for the second DP, and so on. Any keys supplied in this form will override the `SMB_SHARES` array entirely. The advantage of using these keys directly is that they can be overridden, supplied directly in recipes, overrides, recipe lists or at the command line.

If you are using **both** a Cloud Distribution Point **and** SMB shares, you need to set the key `CLOUD_DP` to `True`. This is not necessary if you are only using a Cloud Distribution Point.

    defaults write ~/Library/Preferences/com.github.autopkg.plist CLOUD_DP -bool True

### Jamf Account Privileges

It is recommended to give the service account only the permissions it needs to do its work. The service account will need `Create`, `Read`, and `Update` privileges on some or all of the following, or even more than these, depending which processors you use:

* Jamf Pro Server Objects:
  * Categories
  * Cloud Distribution Point (only needs "Read")
  * Computer Extension Attributes
  * Smart Computer Groups
  * Static Computer Groups
  * File Share Distribution Points (if using a File Share Distribution Point - only needs "Read")
  * Jamf Content Distribution Server Files (if using JCDS)
  * Packages
  * Policies
  * Scripts
  * macOS Configuration Profiles
  * iOS Configuration Profiles
  * Mac Applications
  * Patch Policies
  * Patch Software Titles (required by `JamfPatchUploader`) 

If you are using the `jcds_mode` option in conjunction with `JamfPackageUploader`, and your Jamf instance is configured to use Single Sign-On, your AutoPkg service account will require `Read` and `Update` privileges on SSO settings. 

If you are using `jcds2_mode` option in conjunction with `JamfPackageUploader`, you need to add `Create` privileges on Jamf Content Distribution Server Files.

If you use the `JamfPackageCleaner` processor, you will need to add `Delete` permissions to Packages.

If you use the `JamfPolicyDeleter` processor, you will need to add `Delete` permissions to Policies.

If you use the `JamfPolicyLogFlusher` processor, you will need to add `Delete` permissions to Policies and enable `Flush Policy Logs` in the Jamf Pro Server Actions.

If you use the `JamfPrivilegesUploader` processor, it is recommended that you run this manually with a different account to normal AutoPkg runs. To do this, use the following arguments to override the normal credentials: `--key API_USERNAME=someusername --key API_PASSWORD=somepassword`

## Uploading a package only

For people who just want to upload a package, `JamfPackageUploader.py` can be run as a post-processor, e.g.:

    autopkg run FoldingAtHome.pkg --post com.github.grahampugh.jamf-upload.processors/JamfPackageUploader

The processor could also be added to an override, or a new `-pkg-upload.jamf` recipe could be made, with the `.pkg` recipe as its parent. 

> Please do not use the `.jss` suffix for a package-upload-only recipe if you publish it, as that would confuse the recipe with recipes that use JSSImporter. I suggest `-pkg-only.jamf.recipe`.

The package at `pkg_path` will be uploaded to Jamf Pro if a package of the same name is not already on the server. If no `pkg_path` is supplied, `JamfPackageUploader` will check if the file at `pathname` ends with `.pkg` and will use this package. This has the potential, in certain circumstances, to run the `.download` recipe directly:

    autopkg run AdoptOpenJDK11_Signed.download --post com.github.grahampugh.jamf-upload.processors/JamfPackageUploader --key pkg_path="%pathname%"

> Note that you don't have control over the package name if you upload a package directly from a `.download` recipe. You can override the `pkg_name` key in the command line, but there is no way to populate the `version` key into the `pkg_name` key by this method. If no version is provided in a `.download` recipe I recommend that you use or create a `.pkg` recipe to achieve this.

## Example recipes

I have published some example/reference `.jamf` recipes at [grahampugh-recipes:Jamf_Recipes](https://github.com/autopkg/grahampugh-recipes/tree/main/Jamf_Recipes). To try out these recipes, don't forget to add this repo to your AutoPkg repo-list:

    autopkg repo-add grahampugh-recipes

Then you can try out a recipe, for example the Firefox recipe:

    autopkg make-override Firefox.jamf
    autopkg run -v Firefox.jamf

I encourage you to try verbose runs (`-vv`) and very verbose runs (`-vvv`) to see the extent of output that is made available for debugging.

Example recipes involving scripts and profiles can also be found at [autopkg/grahampugh-recipes:Jamf_Script_Recipes](https://github.com/autopkg/grahampugh-recipes/tree/main/Jamf_Script_Recipes) and [grahampugh/recipes-yaml:Jamf_Profile_Recipes](https://github.com/autopkg/grahampugh-recipes/tree/main/Jamf_Profile_Recipes) respectively. The templates are all found in [autopkg/grahampugh-recipes:Jamf_Templates](https://github.com/autopkg/grahampugh-recipes/tree/main/Jamf_Templates).

## Known issues

- Mounting and/or unmounting may fail if you have the **Jamf Admin** app open and connected to the same FileShare that you have configured. It is therefore safest to close **Jamf Admin** before running AutoPkg recipes that use the `JamfPackageUploader` processor.

- An API account password must not have an exclamation mark (`!`) in it, otherwise authentication will fail.

## Raising issues and bug reports

Please raise any new issues concerning the processors in this repo, **not** in `autopkg/grahampugh-recipes`.
