Here's a current list of processors and their basic functions:

| Processor | Object type | API type | Action |
|--------|--------|--------|--------|
| [`JamfAccountUploader`](JamfAccountUploader) | Accounts | Classic | Create/Update |
| [`JamfAPIRoleUploader`](JamfAPIRoleUploader) | API Roles | Pro | Create/Update |
| [`JamfAPIClientUploader`](JamfAPIClientUploader) | API Clients | Pro | Create/Update |
| [`JamfCategoryUploader`](JamfCategoryUploader) | Categories | Pro | Create/Update |
| [`JamfComputerProfileUploader`](JamfComputerProfileUploader) | Computer Configuration Profiles | Classic | Create/Update |
| [`JamfComputerGroupUploader`](JamfComputerGroupUploader) | Computer Groups (Smart and Static) | Classic | Create/Update |
| [`JamfComputerGroupDeleter`](JamfComputerGroupDeleter) | Computer Groups (Smart and Static) | Classic | Delete |
| [`JamfComputerPreStageUploader`](JamfComputerPreStageUploader) | Computer PreStage Enrollments | Pro | Create/Update |
| [`JamfComputerStaticGroupUploader`](JamfComputerStaticGroupUploader) | Static Computer Groups | Pro | Create/Update |
| [`JamfDirectoryServiceGroupEncoder`](JamfDirectoryServiceGroupEncoder) | Directory Service Groups | Pro | Resolve/encode a Directory Service group name for use in smart group criteria |
| [`JamfDockItemUploader`](JamfDockItemUploader) | Dock Items | Pro | Create/Update |
| [`JamfExtensionAttributeUploader`](JamfExtensionAttributeUploader) | Extension Attributes | Pro | Create/Update |
| [`JamfExtensionAttributePopupChoiceAdjuster`](JamfExtensionAttributePopupChoiceAdjuster) | Extension Attributes | Pro | Add/remove choices from a pop-up-style EA |
| [`JamfIconUploader`](JamfIconUploader) | Icons | Pro | Upload/Replace |
| [`JamfMacAppUploader`](JamfMacAppUploader) | Mac Applications (VPP apps) | Classic | Update/Clone |
| [`JamfMobileDeviceAppUploader`](JamfMobileDeviceAppUploader) | Mobile Device Applications (VPP apps) | Classic | Update/Clone |
| [`JamfMobileDeviceExtensionAttributeUploader`](JamfMobileDeviceExtensionAttributeUploader) | Mobile Device Extension Attributes | Pro | Create/Update |
| [`JamfMobileDeviceGroupUploader`](JamfMobileDeviceGroupUploader) | Mobile Device Groups (Smart and Static) | Classic | Create/Update |
| [`JamfMobileDeviceProfileUploader`](JamfMobileDeviceProfileUploader) | Mobile Device Configuration Profiles | Classic | Create/Update |
| [`JamfMobileDeviceStaticGroupUploader`](JamfMobileDeviceStaticGroupUploader) | Static Mobile Device Groups | Pro | Create/Update |
| [`JamfMSUPlanUploader`](JamfMSUPlanUploader) | Managed Software Update Plans | Pro | Create |
| [`JamfObjectUploader`](JamfObjectUploader) | Many API object types | Classic, Pro | Create/Update |
| [`JamfObjectDeleter`](JamfObjectDeleter) | Many API object types | Classic, Pro | Delete |
| [`JamfObjectReader`](JamfObjectReader) | Many API object types | Classic, Pro | Download the API object (XML or JSON). Profiles, Scripts and Script-Based Extension Attributes are also downloaded. Optionally, all objects of a specified type can be downloaded, or a list of all objects can be created. |
| [`JamfObjectStateChanger`](JamfObjectStateChanger) | Policies, Computer Extension Attributes, App Installers | Classic, Pro | Update |
| [`JamfPackageUploader`](JamfPackageUploader) | Packages | Pro | Upload/Replace and Create/Update metadata |
| [`JamfPkgMetadataUploader`](JamfPkgMetadataUploader) | Packages | Pro | Create/Update metadata without uploading a package |
| [`JamfPackageCleaner`](JamfPackageCleaner) | Packages | Pro | Delete old packages |
| [`JamfPackageRecalculator`](JamfPackageRecalculator) | Packages | Pro | Recalculate package checksums |
| [`JamfPatchChecker`](JamfPatchChecker) | Patch Titles | Classic | Checks Patch Software Titles | 
| [`JamfPatchUploader`](JamfPatchUploader) | Patch Policies | Classic | Create/Update | 
| [`JamfPolicyUploader`](JamfPolicyUploader) | Policies | Classic | Create/Update |
| [`JamfPolicyDeleter`](JamfPolicyDeleter) | Policies | Classic | Delete |
| [`JamfPolicyLogFlusher`](JamfPolicyLogFlusher) | Policies | Classic | Flushes policy logs |
| [`JamfSchemaLister`](JamfSchemaLister) | API endpoints | Pro, Classic | List available API object types |
| [`JamfScopeAdjuster`](JamfScopeAdjuster) | Any scopeable object type | - | Adjusts the scope of an XML object |
| [`JamfScriptUploader`](JamfScriptUploader) | Scripts | Pro | Create/Update |
| [`JamfSoftwareRestrictionUploader`](JamfSoftwareRestrictionUploader) | Restricted Software | Classic | Create/Update |
| [`JamfUnusedPackageCleaner`](JamfUnusedPackageCleaner) | Packages | Pro | Delete unused packages |

Note that although the Pro and Classic APIs are listed here, the Jamf Platform API can be used to interact with Pro and Classic endpoints.

Additionally, there are some processors used for associated tasks:

| Processor | Action |
|--------|--------|
| [`AppStoreInfoProvider`](AppStoreInfoProvider) | Get information about App Store apps |
| [`ConvertGroupXMLtoJSON`](ConvertGroupXMLtoJSON) | Convert an XML-based smart group template to JSON for use with the Jamf Pro API |
| [`JamfUploaderJiraIssueCreator`](JamfUploaderJiraIssueCreator) | Create a Jira Issue for certain operations |
| [`JamfUploaderSlacker`](JamfUploaderSlacker) | Send notifications to a Slack channel for certain operations |
| [`JamfUploaderTeamsNotifier`](JamfUploaderTeamsNotifier) | Send notifications to a Microsoft Teams channel for certain operations |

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

## Known issues

- Mounting and/or unmounting may fail if you have the **Jamf Admin** app open and connected to the same FileShare that you have configured. It is therefore safest to close **Jamf Admin** before running AutoPkg recipes that use the `JamfPackageUploader` processor.

- An API account password must not have an exclamation mark (`!`) in it, otherwise authentication will fail.

## Raising issues and bug reports

Please raise any new issues concerning the processors in this repo, **not** in `autopkg/grahampugh-recipes`.
