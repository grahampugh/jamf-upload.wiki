`jamf-upload.sh` is a wrapper script for utilising the JamfUploader AutoPkg processors without recipes. 

My primary use-case for this is testing new features and bugs in the processors, but it could be used for standalone workflows, as a replacement for the Standalone upload scripts.

Use Requires AutoPkg to be installed, but it shouldn't need to be configured. However, you do need to supply credentials to interact with Jamf Pro, either using the `--url`, `--user` and `--pass` options, or by pointing to a prefs file containing those values (e.g. an existing AutoPkg prefs file), with the `--prefs` option.

Here are the possible options:

```
Usage: 
./jamf-upload.sh [object_type] [--help] [arguments]

Valid object types:
    category
    group | computergroup
    profile | computerprofile
    ea | extensionattribute
    pkg | package
    policy
    restriction | softwarerestriction
    script

Arguments:
    --prefs <path>          Inherit AutoPkg prefs file provided by the full path to the file
    -v[vvv]                 Set value of verbosity
    --url <JSS_URL>         The Jamf Pro URL
    --user <API_USERNAME>   The API username
    --pass <API_PASSWORD>   The API user's password
    --recipe-dir <RECIPE_DIR>

Category arguments:
    --name <string>         The name
    --priority <int>        The priority
    --replace               Replace existing item

Computer Group arguments:
    --name <string>         The name
    --template <path>       XML template
    --key X=Y               Substitutable values in the template. Multiple values can be supplied
    --replace               Replace existing item

Computer Profile arguments:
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

Extension Attribute arguments:
    --name <string>         The name
    --script <path>         Full path of the script to be uploaded
    --key X=Y               Substitutable values in the template. Multiple values can be supplied
    --replace               Replace existing item

Package arguments:
    --name <string>         The name
    --pkg <path>            Full path to the package to uplaod
    --priority <int>        The priority
    --category <string>     The category. Must exist.
    --smb-url <url>         URL of the fileshare distribution point (on prem only)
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
    --replace               Replace existing item

Policy arguments:
    --name <string>         The name
    --template <path>       XML template
    --icon <path>           Full path to an icon file for Self Service policies
    --key X=Y               Substitutable values in the template. Multiple values can be supplied
    --replace               Replace existing item
    --replace-icon          Set to replace the existing icon if it has the same name

Script arguments:
    --name <string>         The name
    --script <path>         Full path of the script to be uploaded
    --key X=Y               Substitutable values in the script. Multiple values can be supplied
    --script_parameter[4-11]
                            Script parameter labels 
    --replace               Replace existing item

Software Restriction arguments
    --name <string>         The name
    --template <path>       XML template
    --process_name          Process name to restrict
    --display_message       Message to display to users when the restriction is invoked
    --match_exact_process_name
                            Match only the exact process name if True
    --send_notification     Send a notification when the restriction is invoked if True
    --kill_process          Kill the process when the restriction is invoked if True
    --delete_executable     Delete the executable when the restriction is invoked if True
    --replace               Replace existing item
```

## Examples:

### Uploading a category

As a minimum, the `--prefs` need to have the Jamf Pro Server credentials in it.

```
./jamf-upload.sh category \
    --prefs ~/Library/Preferences/com.github.autopkg.plist \
    --name JamfUploadTest \
    --priority 18 \
    -vv
```

### Uploading a package

```
./jamf-upload.sh pkg \
    --prefs ~/Library/Preferences/com.github.autopkg.plist \
    --pkg python_recommended_signed-3.9.5.09222021234106.pkg \
    --category JamfUploadTest \
    -v
```

### Uploading a computer profile

In this example, we are supplying a template (`ProfileTemplate-test-users.xml`), and a payload `.plist` file (`com.bombich.ccc.plist`). Note that we need to supply a `--recipe-dir` parameter, even though we are not using a recipe. This acts as a fake repo base directory, under which the JamfUploader processors will look for the templates that are specified. Otherwise you may be able to supply the full path to each template:

```
./jamf-upload.sh profile \
    --prefs ~/Library/Preferences/com.github.autopkg.plist \
    --name "Carbon Copy Cloner" \
    --recipe-dir /path/to/folder-with-templates \
    --template ProfileTemplate-test-users.xml \
    --payload com.bombich.ccc.plist \
    --identifier com.bombich.ccc \
    --category JamfUploadTest \
    --organization "Graham Pugh Inc." \
    --description "Amazing test profile" \
    --computergroup "Testing" \
    -vv \
    --key REGISTRATION_CODE="FAKE-CODE" \
    --key REGISTRATION_EMAIL="no@yes.com" \
    --key REGISTRATION_NAME="MyCorp License Administration" \
    --key REGISTRATION_PRODUCT_NAME='Carbon Copy Cloner 6 Volume License' \
    --replace
```

### Uploading a software restriction

In this example, we are supplying a template (`RestrictionTemplate-singlegroup.xml`). Note that we need to supply a `--recipe-dir` parameter, even though we are not using a recipe. This acts as a fake repo base directory, under which the JamfUploader processors will look for the templates that are specified. Otherwise you may be able to supply the full path to each template:

```
./jamf-upload.sh restriction \
    --prefs ~/Library/Preferences/com.github.autopkg.plist \
    --name "Restrict Carbon Copy Cloner" \
    --recipe-dir /path/to/folder-with-templates \
    --template RestrictionTemplate-singlegroup.xml \
    --process_name "Carbon Copy Cloner" \
    --display_message "Carbon Copy Cloner is not allowed." \
    --match_exact_process_name \
    --kill_process \
    --computergroup Testing \
    -vvv \
    --replace
```