# JamfUploader - an introduction

JamfUploader is the name given to a set of [AutoPkg](https://github.com/autopkg/autopkg) Processors designed to interact with Jamf Pro. Most (but not all) of these processors are concerned with uploading things to a Jamf Pro Server. The Jamf Pro, Classic, and Platform APIs are supported.

These may be added to [AutoPkg](https://github.com/autopkg/autopkg) recipes in sequence, to perform simple or complex workflows involving the Jamf Pro API.

> **For an introduction into JamfUploader, watch the 2021 JNUC presentation [Making package uploading and deployment easier with JamfUploader](https://www.youtube.com/watch?v=srz4U9RHliQ)** by Graham Pugh and Anthony Reimer.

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

## Note

This repo contains the latest version of the `JamfUploader` processors. 

Stable versions of the processors are hosted in the [autopkg/grahampugh-recipes](https://github.com/autopkg/grahampugh-recipes) repo, in the [JamfUploaderProcessors](https://github.com/autopkg/grahampugh-recipes/tree/main/JamfUploaderProcessors) folder).

---

# jamf-upload.sh Script

The `jamf-upload.sh` script provides a way of utilising the framework provided by the `JamfUploader` processors, without writing recipes. This is most useful for simple, one-off tasks such as uploading a script or package, or deleting an object. It is designed to be run using command line flags, which means it can be called as part of wrapper scripts that may perform repetitive identifiable tasks, reducing the need for writing bespoke API scripts or commands, or using tools like Postman.

For more information and usage instructions, please go to the [jamf-upload.sh wiki page](https://github.com/grahampugh/jamf-upload/wiki/jamf-upload.sh).

---

# Resources

The JamfUploader project has been mentioned in various blog posts and presentations. Here are some I found, please feel free to send me any missing links:

- [JamfUploader - new AutoPkg processors for importing packages to Jamf Pro](https://grahamrpugh.com/2020/12/14/introducing-jamf-upload.html), blog post by Graham Pugh.
- [Integrating AutoPkg into Jamf Pro](https://maclabs.jazzace.ca/2020/12/29/integrating-autopkg-jamfpro.html), blog post by Anthony Reimer.
- [YAML-formatted AutoPkg recipes can now be run natively without conversion to plist](https://grahamrpugh.com/2021/03/02/autopkg-native-yaml-recipes.html), blog post by Graham Pugh.
- [AutoPkg - verify and update trust information on all recipes in a recipe-list](https://grahamrpugh.com/2021/08/31/autopkg-update-trust-info-recipe-list.html), blog post by Graham Pugh.
- [JNUC Presentation - 21 October 2021 - Making package uploading and deployment easier with JamfUploader](https://grahamrpugh.com/2021/10/21/jnuc-presentation-jamfuploader-session.html), conference presentation by Anthony Reimer and Graham Pugh.
- [How do changes to the Jamf Pro API authentication affect JamfUploader and JSSImporter?](https://grahamrpugh.com/2022/02/16/jssimporter-jamf-pro-api-token-auth.html), blog post by Graham Pugh.
- [JamfPackageUploader 'JCDS-mode' for a new way to upload packages to Jamf Cloud](https://grahamrpugh.com/2022/04/19/jamfuploader-jcds-mode.html), blog post by Graham Pugh.
- [JamfRecipeMaker - use AutoPkg to make Jamf recipes automatically!](https://grahamrpugh.com/2022/05/03/jamf-recipe-maker.html), blog post by Graham Pugh.
- [Comparing a JamfUploader recipe to a standard JSSImporter recipe](https://grahamrpugh.com/2022/05/13/jss-to-jamf-recipes.html), blog post by Graham Pugh.
- [Stage packages to production with AutoPkg and JamfUploader](https://grahamrpugh.com/2022/07/10/staging-jamf-recipes-to-production.html), blog post by Graham Pugh.
- [Create Dock Items With Autopkg](https://blog.eisenschmiede.com/posts/create-dock-items-with-autopkg/), blog post by Marcel Kessler.
- [JamfPatchUploader: Automate Jamf’s Patch Management with AutoPkg](https://blog.eisenschmiede.com/posts/jamfpatchuploader-automate-jamfs-patch-management-with-autopkg/), blog post by Marcel Kessler.
- [MacAdmins Presentation - 14 July 2022 - Demystifying JamfUploader](https://grahamrpugh.com/2022/07/22/macadmins-presentation-jamfuploader.html), conference presentation by Anthony Reimer and Graham Pugh.
- [Demystifying JamfUploader at MacAdmins](https://maclabs.jazzace.ca/2022/07/14/jamfuploader.html), blog post by Anthony Reimer.
- [MacAdmins Podcast, Episode 276: Big Changes to Jamf APIs and JSSImporter](https://grahamrpugh.com/2022/08/19/macadmins-podcast.html), MacAdmins Podcast appearance by Graham Pugh.
- [JamfPatchUploader: Manually manage Patch Policies](https://blog.eisenschmiede.com/posts/jamfpatchuploader-manually-manage-patch-policies/), blog post by Marcel Kessler.
- [Clean up your packages in Jamf Pro automatically with JamfPackageCleaner](https://grahamrpugh.com/2023/04/25/JamfPackageCleaner.html), blog post by Graham Pugh.
- [Introducing JCDS 2.0 for uploading packages to Jamf Pro Cloud distribution points](https://grahamrpugh.com/2023/08/21/introducing-jcds2.html), blog post by Graham Pugh.
- [Automated Jamf Patch Workflows](https://lazymacadmin.github.io/2023/09/11/automated-jamf-patch-workflow.html), a blog post by Drew Barnes.
- [Using AutoPKG with GitHub Actions](https://github.com/bolaussen/fastly-autopkg), resources related to a JNUC presentation by Betsy Olaussen.

---

# Acknowledgements

The following people have contributed especially significantly to this project:

- @zackn9ne - early contributions to the python project.
- @MLBZ521 - various functionality improvements and bug fixes.
- @Marschelloss - contributed the `JamfPatchUploader` and `JamfDockItemUploader` processors.
- @jc0b - contributed the `JamfUploaderTeamsNotifier` processor.
- @everettallen - provided additional help with Notifier processors.
- @novaksam - helped provide code to support multiple package distribution points for `JamfPackageUploader`.
- @mosen and @rodgerramjet - provided the logic for `jcds_mode` (now deprecated).
- @cr3ation - contributed the `JamfPackageCleaner` processor.
- @neilmartin83 - contributed the `JamfScopeAdjuster` and `JamfExtensionAttributePopupChoiceAdjuster` processors. 
- @jazzace - has contributed to the project's documentation and knowledge sharing in many ways
- @mpanighetti - also helped with documentation

Many other people have also made contributions to this project, be that via GitHub PRs, Issues, or feedback in the MacAdmins Slack. Thank you all!

---

## Additional Resources

### JamfCLIRunner

[JamfCLIRunner](https://github.com/autopkg/grahampugh-recipes/tree/main/JamfCLI-Runner) is a sister processor to JamfUploader. `JamfCLIRunner` uses the [jamf-cli](https://github.com/Jamf-Concepts/jamf-cli) tool as the API engine. This allows AutoPkg recipes to be constructed not only for Jamf Pro/Classic API endpoints, but also for Jamf Platform, Protect, and School API endpoints.

### Jamf-API-Tool

The Jamf-API-Tool uses the Jamf Pro/Classic API endpoints to perform discovery tasks, such as finding unused packages. Please go to [Jamf API Tool](https://github.com/grahampugh/jamf-upload/wiki/Jamf-API-Tool)
