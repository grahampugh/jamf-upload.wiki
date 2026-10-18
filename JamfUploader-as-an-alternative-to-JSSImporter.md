## Introduction

These processors can be used instead of JSSImporter to perform an analogous workflow. The modular processors mean there is a higher degree of flexibility than JSSmporter. For example:

- You can create/update categories, scripts, extension attributes and computer groups from an AutoPkg recipe independent of policies.
- You can supply script parameter values to policies as well as parameter titles to scripts all in the same recipe.
- There is no need to supply a template XML file to upload scripts or extension attributes.
- Dependent icon, script and template files do not need to be copied to a `RecipeOverride` folder - they will be found if they are anywhere in the `RECIPE_SEARCH_DIRS`.
- You can create as many policies in one recipe as you like.
- You can add as many packages to a policy as you like.
- There is full flexibility as to whether you wish to replace (update) existing categories, packages, computer groups, scripts, extension attributes, policies and self-service policy icons.
- AutoPkg `.download` recipes that provide a `pkg` directly can be used as a parent recipe to `.jamf` recipes - no need for a `.pkg` recipe. 

This additional flexibility means a slight increase in complexity of recipes and templates. Over time, I intend to provide extensive documentation, examples and automation scripts to make adoption of the Jamf-Upload Processors as easy as possible.

## Making a `.jamf` recipe

There are myriad variations of how you may want your policies in Jamf to look, and what is scoped. As a basis, here I explain how to set up a recipe that replicates the JSSImporter "standard" `.jss` recipe format. This provides the following:

- A category is created with the `category_name` input variable, if not already on the Jamf Pro server.
- The package is uploaded, with its category determined by the `pkg_category` input variable.
- A Smart Computer Group is created or updated, called `%NAME%-update-smart`, where `NAME` is determined in the input variables of the recipe. Normally, `NAME` corresponds to the Application Name, e.g. `Google Chrome`, `Visual Studio Code`, etc. The default criteria of this group is that a computer is in the `Testing` Computer Group, and the application is installed, but not the current version.
- A policy is created or updated, called `Install Latest %NAME%`. The policy is given `Testing` category and scoped to the `%NAME%-update-smart` smart group. The install and reinstall buttons are given the label `Install %version%` where `version` was determined in the parent recipes. A Self Service Description is provided. The Self Service Name and Category match the policy name and category respectively.
- The application icon is uploaded to the policy if it has not previously been uploaded, or the name does not match the existing icon.

These recipes can substitute for existing `.jss` recipes with no change in workflow, i.e. you do not need to change your policy names. 

However, the `PolicyTemplate.xml` used in `.jss` recipes cannot be used with `.jamf` recipes. This repo provides the replacement which is called `PolicyTemplate-install-latest.xml`. This policy template is designed to be more flexible than those used in JSSImporter - you can completely override the policy name, self service name and install/reinstall button labels. 

Note that there is no `PROD_NAME` variable in `.jamf` recipes (I never knew what this variable was used for). You can set names up for the policy and Self Service Display Name as you wish with any variable name. However, please note that the policy name that is passed to the template must match the value of `policy_name` that is passed directly to the `JamfPolicyUploader` processor. Therefore it is recommended to set a value for `POLICY_NAME` and apply this to both the `policy_name` key of the processor and the `name` key in the Policy Template (`policy/general/name`).   

Similarly, the `SmartGroupTemplate.xml` is slightly changed in comparison to that provided for the standard `.jss` recipes. Here, we provide `SmartGroupTemplate-update-smart.xml`. Note that the `GROUP_NAME` value is provided in the Inputs, and by default is `%NAME%-update-smart`. I have kept the `JSS_INVENTORY_NAME` key that is used in JSSImporter, which by default equates to `%NAME%.app` but can be overridden.

> Please do not use the `.jss` suffix for recipes that use these new processors if you publish it, as that would confuse the recipe with recipes that use JSSImporter. I suggest `.jamf.recipe`.

## Packages in `.jamf` recipes

The package at `pkg_path` will be uploaded to Jamf Pro if a package of the same name is not already on the server. If no `pkg_path` is supplied, `JamfPackageUploader` will check if the file at `pathname` ends with `.pkg` and will use this package. 

> Note that `.download` recipes that download a package directly may not provide a version, and the name of the file may not conform to your standard naming convention. If a `.pkg` recipe exists, I recommend using this as the parent, and if not, and the `.download` recipe does not provide a version, I recommend that you write a `.pkg` recipe rather than add a `Versioner` processor to your `.jamf` recipe.

If you wish to enforce the overwrite of an existing package, set `replace_pkg` to `True`. I do not recommend this being set by default as it would hugely extend your AutoPkg run time, potentially unnecessarily, and also because package upload to Jamf Pro is not 100% reliable. I would therefore recommend only to override this value from the command line when you need to replace a package of the same name because something has changed, e.g.:

    AutoPkg run GoogleChrome.jamf --key replace_pkg=True

When a package already exists on the server and is not overwritten, the computer group and policy are not touched when using standard `.jamf` recipes as provided in this repo. This default is achieved using the `StopProcessingIf` processor, with the predicate set by default to `pkg_uploaded == False`, and is equivalent to setting `STOP_IF_NO_JSS_UPLOAD` to `True` when using JSSImporter. To override this default and force the creation/overwriting of the smart group and policy in the recipe every time, set the `UPDATE_PREDICATE` value to `FALSEPREDICATE`.

## Scripts and Extension Attributes in `.jamf` recipes

Unlike JSSImporter, Scripts and Extension Attributes do not require XML templates. Simply provide the path to the script/extension attribute. There are additional keys for each type of script that are provided directly in the recipe rather than via a template. 

For scripts, the following keys are assignable:

| Key                  | Default Value | Description                            |
|----------------------|---------------|----------------------------------------|
| `script_path`        |               | Full path to the script to be uploaded |
| `script_name`        | filename      | Name of the script in Jamf             |
| `script_category`    |               | Script category                        |
| `script_priority`    | AFTER         | Script priority (BEFORE or AFTER)      |
| `osrequirements`     |               | Script OS requirements                 |
| `script_info`        |               | Script info field                      |
| `script_notes`       |               | Script notes field                     |
| `script_parameter4`  |               | Script parameter 4 title               |
| `script_parameter5`  |               | Script parameter 5 title               |
| `script_parameter6`  |               | Script parameter 6 title               |
| `script_parameter7`  |               | Script parameter 7 title               |
| `script_parameter8`  |               | Script parameter 8 title               |
| `script_parameter9`  |               | Script parameter 9 title               |
| `script_parameter10` |               | Script parameter 10 title              |
| `script_parameter11` |               | Script parameter 11 title              |
| `replace_script`     | False         | Overwrite an existing script if True.  |
| `skip_script_key_substitution`     | False         | Skip key substitution in processing the script  |
| `sleep`         | False         | Pause after running this processor for specified seconds. |


For extension attributes, the following keys are assignable:

| Key                  | Default Value | Description                             |
|----------------------|---------------|-----------------------------------------|
| `ea_name`            |               | Extension Attribute name                |
| `ea_script_path`     |               | Full path to the script to be uploaded  |
| `replace_ea`         | False         | Overwrite an existing category if True. |
| `ea_inventory_display`| False         | Inventory Display value for the EA. |
| `ea_data_type`         | False         | Data type for the EA. One of String, Integer or Date. |
| `sleep`         | False         | Pause after running this processor for specified seconds. |

## Categories in `.jamf` recipes

It is not common to update category objects once created. However, I have made this possible with the `JamfCategoryUploader` processor in case you wish to change the priority of the category while retaining the name. You can assign the `category_priority` key in a `.jamf` recipe. 

Set `replace_category` to `True` to replace an existing category object when changing priority.

## Configuration Profiles in `.jamf` recipes

You can create and update configuration profiles with AutoPkg, using the `JamfComputerProfileUploader` processor. As the name suggests, this can only update computer-based configuration profiles, as Mobile Device profiles have a different API endpoint. I would recommend that you only use this method for creating custom profiles. This is because the Jamf Classic API does not allow for the uploading of signed configuration profiles, so any profile that you upload which includes keys managed by Jamf will be mangled. 

There are two ways in which you can create or update a configuration profile: 

- Similar to how you can upload a plist file to the Jamf Pro GUI to provide a custom payload, you can upload the same plist file using the `JamfComputerProfileUploader` processor. As with the GUI, you must additionally provide the profile name, identifier, organisation and description. These can be supplied in the AutoPkg recipe. What actually happens is that the processor compiles a `mobileconfig` file from the details you provided, generating a new UUID, and uploads it. If you are replacing an existing profile (identified by name), the processor will grab the existing UUID from the server and use the same one. It also ensures that the changes are pushed to all devices.

- The other option is to upload a complete `mobileconfig` file, similar to how you use the "Upload" button in the Jamf Pro GUI. In the case you don't need to supply the profile name, identifier, organisation or description, as these should already be embedded in the `mobileconfig` file. Again, if you are replacing an existing profile (identified by name), the processor will grab the existing UUID from the server and use the same one.

Both methods also need you to provide an XML template, similarly to what you provide for policies and smart groups in JamfUpload and JSSImporter recipes. The `mobileconfig` contents are substituted into the template along with name, category and scope. You can also use the template to determine whether the profile should be issued automatically or made available in Self Service. Unfortunately, a bug (or probably more accurately, an oversight) in the Jamf Pro API means that you cannot upload an icon to a Self Service configuration profile.

Set `replace_profile` to `True` to replace an existing configuration profile object.
