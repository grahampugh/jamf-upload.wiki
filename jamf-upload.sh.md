`jamf-upload.sh` is a wrapper script for utilising the JamfUploader AutoPkg processors without recipes. 

My primary use-case for this is testing new features and bugs in the processors, but it can be used for standalone workflows, as a replacement for the Standalone upload scripts. However, you should consider using [jamf-cli](https://github.com/Jamf-Concepts/jamf-cli) rather than `jamf-upload.sh` for one-off API tasks.

Use Requires AutoPkg to be installed, but it shouldn't need to be configured. However, you do need to supply credentials to interact with Jamf Pro, either using the `--url`, `--user` and `--pass` (or `--clientid` and `--clientsecret`) options, by pointing to a prefs file containing those values (e.g. an existing AutoPkg prefs file) with the `--prefs` option, using credentials stored in the keychain using `set-credentials.sh` or `set-platform-credentials.sh`, or using credentials saved into a `jamf-cli` profile using the `--profile` option.

Here are the possible options:

```
Usage: 
./jamf-upload.sh [object_type] [--help] [arguments]

Valid object types:
    account
    apiclient
    apirole
    category
    computerprestage
    delete | objdelete | objectdelete
    group | computergroup
    groupdelete | computergroupdelete
    mobiledevicegroup
    profile | computerprofile
    mobiledeviceprofile
    ea | extensionattribute | computerextensionattribute
    eapopup | eapopupadjuster
    icon
    jira
    logflush
    list-types | listtypes
    macapp
    mobiledeviceapp
    msu | managedsoftwareupdateplan
    obj | object | classicobj
    patch
    pkg | package
    pkgdata
    pkgclean
    pkgcalc | packagerecalculate
    policy
    policydelete
    policyflush
    read
    restriction | softwarerestriction
    scope
    statechange
    staticcomputergroup
    staticmobiledevicegroup
    script
    slack
    teams
    unusedpkgclean

Arguments:
    --prefs <path>          Inherit AutoPkg prefs file provided by the full path to the file
    -v[vvv]                 Set value of verbosity
    --url <JSS_URL>         The Jamf Pro URL (required even if using Platform API credentials)
    --region (eu|us|apac)   The region that the Jamf Pro tenant is hosted in. This is required when using platform API 
                            credentials and will be used to construct the API base URL for authentication and API calls
    --tenant <TENANT_ID>    The tenant ID for the Jamf Pro platform API
    --user <API_USERNAME>   The API username
    --pass <API_PASSWORD>   The API user's password
    --clientid <ID>         An API Client ID
    --clientsecret <string> An API Client Secret
    --token <string>        A pre-existing bearer token for the Jamf Pro API
    --jamf-cli-profile <JAMF_CLI_PROFILE>
                            A Jamf CLI profile to use to obtain a bearer token
    --recipe-dir <RECIPE_DIR>
                            The directory containing the AutoPkg recipes
    --find-assets-in-parent-repos
                            Also search the recipe repo hierarchy (parent recipes' repos, nearest first)
                            for templates and other assets. Only effective when RECIPE_SEARCH_DIRS and
                            PARENT_RECIPES are available (i.e. when run via AutoPkg).

UPLOAD OPTIONS

Account Upload arguments:
    --name <string>         The name
    --type <string>         The account type. Must be 'user' or 'group'.
    --domain <string>       The LDAP domain name. Must exist.
    --group <string>        The group name. Must exist.
    --template <path>       XML template
    --key X=Y               Substitutable values in the template. Multiple values can be supplied
    --replace               Replace existing item

API Client Upload arguments:
    --name <string>         The name
    --api-client-id <string>
                            The API Client ID
    --api-role-name <string>
                            The API Role name to assign to the API Client
    --enabled               Enable the API Client
    --lifetime <int>        The lifetime of the API Client in seconds
    --replace               Replace existing item

API Role Upload arguments:
    --name <string>         The name
    --template <path>       XML template
    --key X=Y               Substitutable values in the template. Multiple values can be supplied
    --replace               Replace existing item

Category Upload arguments:
    --name <string>         The name
    --priority <int>        The priority
    --replace               Replace existing item

Computer Group Upload arguments:
    --name <string>         The name
    --template <path>       XML template
    --key X=Y               Substitutable values in the template. Multiple values can be supplied
    --replace               Replace existing item

Computer PreStage Upload arguments:
    --name <string>         The name
    --template <path>       XML template
    --key X=Y               Substitutable values in the template. Multiple values can be supplied
    --replace               Replace existing item

Computer Profile Upload arguments:
    --name <string>         The name
    --template <path>       XML template
    --payload <path>        A profile payload
    --mobileconfig <path>   A mobileconfig file
    --identifier <string>   Identifier for the profile
    --category <string>     The category. Must exist.
    --organization <string> Organisation for the profile
    --description <string>  Description for the profile
    --computergroup <str>   Computer Group to set as target in the profile
    --key X=Y               Substitutable values in the script. Multiple values can be supplied
    --replace               Replace existing item
    --retain-scope          Retain existing scope when updating an item

Dock Item Upload arguments:
    --name <string>         The name
    --type <string>         Type of Dock Item - either 'App', 'File' or 'Folder'
    --path <string>         Path of Dock Item - e.g. 'file:///Applications/Safari.app/'
    --replace               Replace existing item

Computer Extension Attribute Upload arguments:
    --name <string>         The name
    --type <string>         The input type, either 'script', 'text', 'popup', 
                            or 'ldap' (default is 'script')
    --data-type <string>    The data type, either 'string', 'integer', or 'date'. 
                            Only used for 'text' and 'popup' input types. Default is 'string'.
    --description <string>  The description
    --disabled              Disable the EA
    --script <path>         Full path of the script to be uploaded
    --ldap-mapping <string> The Directory Service Attribute Mapping. Musst be a valid mapping.
    --choices               Comma-separated list of values for 'popup' input type. 
                            Must be a comma-separated list.
    --inventory-display <string>
                            The inventory display type. One of GENERAL, HARDWARE, OPERATING_SYSTEM, 
                            USER_AND_LOCATION, PURCHASING, EXTENSION_ATTRIBUTES.
    --key X=Y               Substitutable values in the template. Multiple values can be supplied
    --replace               Replace existing item

Generic Object Upload arguments:
    --name <string>         The name
    --id <string>           The ID, can be used instead of --name to specify an ID
    --type <string>         The API object type. This is the name of the key in the XML template.
    --template <path>       XML template
    --output <dir>          Optional directory to output the parsed XML to. Directory must exist.
    --key X=Y               Substitutable values in the template. Multiple values can be supplied
    --replace               Replace existing item

Icon Upload arguments:
    --icon <path>           Full path to an icon file
    --icon-uri <url>        The icon URI from https://ics.services.jamfcloud.com/icon

LDAP Server Upload arguments:
    --name <string>         The name
    --template <path>       XML template
    --key X=Y               Substitutable values in the template. Multiple values can be supplied
    --replace               Replace existing item

Mac App Store App Upload arguments:
    --name <string>         The name
    --cloned-from           The name of the Mac App Store app from which to clone
    --template <path>       XML template
    --key X=Y               Substitutable values in the template. Multiple values can be supplied
    --replace               Replace existing item

Managed Software Update Plan Upload arguments:
    --device-type           Device type, one of computer, mobile_device, apple_tv (case insensitive)
    --version-type          Version type, one of latest_minor, latest_major, specific_version (case insensitive)
    --version               Specific version, only required if version_type is set to specific_version
    --group                 Computer or Mobile Device Group name
    --days                  Days until forced install deadline

Mobile Device App Upload arguments:
    --name <string>         The name
    --cloned-from           The name of the Mobile Device app from which to clone
    --template <path>       XML template
    --appconfig <path>      AppConfig file
    --key X=Y               Substitutable values in the template and AppConfig. Multiple values can be supplied
    --replace               Replace existing item

Mobile Device Extension Attribute Upload arguments:
    --name <string>         The name
    --type <string>         The input type, either 'text', 'popup', 
                            or 'ldap' (default is 'script')
    --data-type <string>    The data type, either 'string', 'integer', or 'date'. 
                            Only used for 'text' and 'popup' input types. Default is 'string'.
    --description <string>  The description
    --ldap-mapping <string> The Directory Service Attribute Mapping. Musst be a valid mapping.
    --choices               Comma-separated list of values for 'popup' input type. 
                            Must be a comma-separated list.
    --inventory-display <string>
                            The inventory display type. One of GENERAL, HARDWARE, OPERATING_SYSTEM, 
                            USER_AND_LOCATION, PURCHASING, EXTENSION_ATTRIBUTES.
    --key X=Y               Substitutable values in the template. Multiple values can be supplied
    --replace               Replace existing item

Mobile Device Group Upload arguments:
    --name <string>         The name
    --template <path>       XML template
    --key X=Y               Substitutable values in the template. Multiple values can be supplied
    --replace               Replace existing item

Mobile Device Profile Upload arguments:
    --name <string>         The name
    --template <path>       XML template
    --mobileconfig <path>   A mobileconfig file
    --identifier <string>   Identifier for the profile
    --category <string>     The category. Must exist.
    --organization <string> Organisation for the profile
    --description <string>  Description for the profile
    --mobiledevicegroup <string>
                            Mobile Device Group to set as target in the profile
    --key X=Y               Substitutable values in the script. Multiple values can be supplied
    --replace               Replace existing item

Package Upload arguments:
    --name <string>         The package display name
    --pkg_name <path>       The package filename
    --pkg <path>            Full path to the package to upload
    --priority <int>        The priority
    --category <string>     The category. Must exist.
    --smb-url <url>         URL of the fileshare distribution point (on premises Jamf Pro only)
    --smb-user <SMB_USERNAME>
                            Username with share access
    --smb_pass <SMB_PASSWORD>
                            Password of the user
    --info <string>         Pkg information field
    --notes <string>        Pkg notes field
    --reboot_required       Set the 'reboot required' option
    --os-requirement <string>
                            Set OS requirement for the pkg
    --required-processor <string>
                            Set CPU type requirement for the pkg
    --send-notification     Set to send a notification when the package is installed
    --replace-pkg-metadata  Set to replace the pkg metadata if no package is uploaded
    --skip-metadata-upload  Set to skip pkg metadata upload
    --replace               Replace existing item
    --jcds                  Deprecated, ignored 
    --jcds2                 Use jcds endpoint for package upload to JCDS 
    --aws                   Use AWS CDP for package upload. Requires aws-cli to be installed 
    --api                   Use v1/packages endpoint for package upload to cloud DP
    --recalculate           Recalculate packages if using --jcds2 or --api modes
    --md5                   Use MD5 hash instead of SHA512. Required for packages 
                            to be installable via MDM InstallEnterpriseApplication

Package Metadata Upload arguments:
    --name <string>         The package display name
    --pkg <path>            The package filename
    --priority <int>        The priority
    --category <string>     The category. Must exist.
    --info <string>         Pkg information field
    --notes <string>        Pkg notes field
    --reboot_required       Set the 'reboot required' option
    --os-requirement <string>
                            Set OS requirement for the pkg
    --required-processor <string>
                            Set CPU type requirement for the pkg
    --send-notification     Set to send a notification when the package is installed
    --replace               Set to replace the pkg metadata if no package is uploaded

Policy Upload arguments:
    --name <string>         The name
    --template <path>       XML template
    --icon <path>           Full path to an icon file for Self Service policies
    --key X=Y               Substitutable values in the template. Multiple values can be supplied
    --replace               Replace existing item
    --replace-icon          Set to replace the existing icon if it has the same name
    --retain-scope          Retain existing scope when updating an item

Patch Policy Upload arguments:
    --name <string>         The patch policy name
    --pkg <path>            Name of the package to uplaod
    --version <string>      The package (or app) version
    --title <string>        The patch software title
    --template <path>       XML template
    --policy <string>       Name of an existing policy containing the desired icon for the patch policy
    --key X=Y               Substitutable values in the template. Multiple values can be supplied
    --replace               Replace existing item

Script Upload arguments:
    --name <string>         The name
    --script <path>         Full path of the script to be uploaded
    --key X=Y               Substitutable values in the script. Multiple values can be supplied
    --parameter[4-11]
                            Script parameter labels 
    --skip-substitution
                            Skip substitution of variables in the script
    --replace               Replace existing item

Software Restriction Upload arguments:
    --name <string>         The name
    --template <path>       XML template
    --process-name          Process name to restrict
    --display-message       Message to display to users when the restriction is invoked
    --match-exact-process-name
                            Match only the exact process name if True
    --send-notification     Send a notification when the restriction is invoked if True
    --kill-process          Kill the process when the restriction is invoked if True
    --delete-executable     Delete the executable when the restriction is invoked if True
    --key X=Y               Substitutable values in the template. Multiple values can be supplied
    --replace               Replace existing item

Static Computer Group Upload arguments:
    --name <string>         The name
    --description <string>  The description
    --clear                 Clear existing group memberships instead of retaining them 
                            when updating an existing group
    --replace               Replace existing item

READ OPTIONS

API Object Read arguments:
    --name <string>         The object name, if --all is not specified
    --all                   Read all objects
    --list                  Output a list all objects and nothing else
    --type <string>         The object type (e.g. policy)
    --settings-key          For settings-style endpoints, specify a key to get the value of
    --elements-to-remove <string>
                            Comma-separated list of XML elements to remove from the downloaded object
    --elements-to-retain <string>
                            Comma-separated list of XML elements to retain in the downloaded object
    --output <string>       Optional path to output the parsed XML to. Directories to path must exist.

LIST-TYPES OPTIONS

Schema Lister arguments:
    --api-filter <string>   Filter by API type: 'all', 'classic', or 'jpapi' (default: 'all')
    --show-deprecated       Include deprecated endpoints in the output
    --output <dir>          Optional directory to output the schema listing to a file. Directory must exist.

DELETE OPTIONS

API Object Delete arguments:
    --name <string>         The object name
    --type <string>         The object type (e.g. policy)

Computer Group Delete arguments:
    --name <string>         The computer group name

Policy Delete arguments:
    --name <string>         The policy name

MISCELLANEOUS ACTIONS OPTIONS

Extension Attribute Popup Choice Adjuster arguments:
    --template <path>       XML template
    --operation <string>    The operation to perform, either 'add' or 'remove'
    --value <string>        The value to add or remove
    --not-strict            Don't fail if adding a choice value that already exists 
                            or removing a choice value that does not exist in the raw object
    --output <dir>          Optional directory to output the parsed XML to. Directory must exist.

Package Clean arguments:
    --name <string>         The name to match
    --smb-url <url>         URL of the fileshare distribution point (on premises Jamf Pro only)
    --smb-user <SMB_USERNAME>
                            Username with share access
    --smb_pass <SMB_PASSWORD>
                            Password of the user
    --dry-run               Dry run mode. No files will be deleted.

Unused Package Clean arguments:
    --smb-url <url>         URL of the fileshare distribution point (on premises Jamf Pro only)
    --smb-user <SMB_USERNAME>
                            Username with share access
    --smb_pass <SMB_PASSWORD>
                            Password of the user
    --output <dir>          Optional directory to output the list to a CSV. Directory must exist.
    --dry-run               Dry run mode. No files will be deleted.
    --slack-url <url>       The slack_webhook_url

Package Recalculate arguments: None

Policy Log Flush arguments:
    --name <string>         The policy name
    --interval              The log flush interval

Scope Adjust arguments:
    --template <path>       XML template
    --operation <string>    The operation to perform, either 'add' or 'remove'
    --scope-type <string>   The scope type, either 'target', 'limitation' or 'exclusion'
    --type <string>         The scopeable object type, either 'computer_group', 
                            'mobile_device_group', 'user_group'
    --name <string>         The name of the scopeable object
    --not-strict            Don't fail if adding a scopable object that already exists 
                            or removing a scopable object that does not exist in the raw object
    --not-stripped          Don't strip all XML tags except for general/id and scope
    --output <dir>          Optional directory to output the parsed XML to. Directory must exist.

Object State Change arguments:
    --type <string>         The object type (e.g. policy)
    --name <string>         The name of the API object
    --state <string>        The desired state of the object, either 'enable' or 'disable'
    --retain-data           Retain existing data when disabling the object 
                            (only applicable to computer extension attributes)

NOTIFICATION OPTIONS

Jira notifications arguments:
    --name <string>         The name
    --policy-category <string>
                            The POLICY_CATEGORY
    --pkg-category <string> The PKG_CATEGORY
    --patch-name <string>   The patch policy name
    --pkg-name <string>     The package name
    --version <string>      The package (or app) version
    --patch-uploaded        Pretends that a patch was updated (sets a value to jamfpatchuploader_summary_result)
    --pkg-uploaded          Pretends that a package was uploaded (sets a value to jamfpackageuploader_summary_result)
    --policy-uploaded       Pretends that a policy was uploaded (sets a value to jamfpolicyuploader_summary_result)
    --jira-url <url>        The Jira URL
    --jira-user <string>    The Jira account username
    --jira-api-token <string>
                            The Jira API token
    --jira-project <string> The Jira Project ID
    --jira-issue-type <string>
                            The Jira Issue Type ID
    --jira-priority <string>
                            The Jira Issue Priority ID
    --icon <url>            The Slack icon URL

Slack notifications arguments:
    --name <string>         The name
    --policy-category <string>
                            The POLICY_CATEGORY
    --pkg-category <string> The PKG_CATEGORY
    --pkg-name <string>     The package name
    --version <string>      The package (or app) version
    --patch-uploaded        Pretends that a patch was updated (sets a value to jamfpatchuploader_summary_result)
    --pkg-uploaded          Pretends that a package was uploaded (sets a value to jamfpackageuploader_summary_result)
    --policy-uploaded       Pretends that a policy was uploaded (sets a value to jamfpolicyuploader_summary_result)
    --slack-url <url>       The slack_webhook_url
    --slack-user <string>   The Slack user to display
    --icon <url>            The Slack icon URL
    --channel <string>      The Slack channel to post to
    --emoji <string>        the Slack icon emoji

Teams notifications arguments:
    --name <string>         The name
    --policy-category <string>
                            The POLICY_CATEGORY
    --pkg-category <string> The PKG_CATEGORY
    --patch-name <string>   The patch policy name
    --pkg-name <string>     The package name
    --version <string>      The package (or app) version
    --patch-uploaded        Pretends that a patch was updated (sets a value to jamfpatchuploader_summary_result)
    --pkg-uploaded          Pretends that a package was uploaded (sets a value to jamfpackageuploader_summary_result)
    --policy-uploaded       Pretends that a policy was uploaded (sets a value to jamfpolicyuploader_summary_result)
    --teams-url <url>       The teams_webhook_url
    --teams-user <string>   The Teams user to display
    --icon <url>            The Slack icon URL
```