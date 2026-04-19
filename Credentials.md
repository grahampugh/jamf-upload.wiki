`JamfUploader` processors can use either Jamf Pro user accounts or API Clients, and can read the credentials from various sources:

* Keychain
* AutoPkg preferences file
* Command line options
* [jamf-cli](https://github.com/Jamf-Concepts/jamf-cli) profiles.

Both the Jamf Pro API and Jamf Platform API can be used to authenticate. JamfUploader will determine the appropriate API based on which authentication credentials are provided.

It is recommended to either use a Jamf Platform Integration or a Jamf Pro Client to authenticate.

## Keychain

It is recommended to use the Keychain to store your API credentials, as this provides the most secure method of authenticating to the API, and also provides the means to store the credentials of multiple Jamf Pro instances without having to supply the credentials each time you switch instances. 

### Jamf Pro API

To import credentials into your Keychain for the Jamf Pro API, run the script in this repo named `set-credentials.sh`. This will ask you to enter the Jamf Pro URL (you can omit `https://`, but please include `.jamfcloud.com` or whatever your domain is, including any port and subdomain if you use these). Then it will ask you for the account name and password (or Client ID and Client Secret - it doesn't care which), store them in the keychain, and verify that they can connect to the Jamf Pro instance.

You still need to provide the URL in your AutoPkg workflow, either in the preferences or via command line, as described below.

### Jamf Platform API

To import credentials into your Keychain for the Jamf Platform API, run the script in this repo named `set-platform-credentials.sh`. This will ask you to enter the AWS region, Tenant ID, Client ID, and Client Secret, store them in the keychain, and verify that they can connect to the Jamf Pro instance.

You still need to provide the region, Tenant ID and Client ID in your AutoPkg workflow, either in the preferences or via command line, as described below.

### jamf-cli Profile

Alternatively, if you have installed [jamf-cli](https://github.com/Jamf-Concepts/jamf-cli), you can provide a `jamf-cli` profile name from which the required authentication credentials are obtained. This can either be credentials for Jamf Platform or for oauth2 (Jamf Pro API) - the correct method will be determined from the profile details obtained.

### Multitenant Jamf Tools users

if you use the [Multitenant-Jamf-Tools](https://github.com/grahampugh/multitenant-jamf-tools) - the `set-api-credentials.sh` script in the Multitenant-Jamf-Tools is compatible with this Keychain feature, so you can use either script.

## Required variables

### Jamf Pro API

The following variable is used to identify the Jamf Pro URL:

- `JSS_URL`

To add this to your AutoPkg preferences, run the following command:

    defaults write com.github.autopkg JSS_URL "https://my.jamfcloud.com"

Alternatively, you can provide the URL as part of your `autopkg` command with the following flag:

    autopkg run SomeRecipe.jamf --key JSS_URL="https://my.jamfcloud.com"

If you have added the credentials for that URL, you don't need to provide the credentials in your preferences file or via the command. However, if you wish to do so, the following variables are used to identify the account credentials"

- `API_USERNAME`
- `API_PASSWORD`

To add these to your AutoPkg preferences, run the following commands:

    defaults write com.github.autopkg API_USERNAME myusername
    defaults write com.github.autopkg API_PASSWORD "myVerySecretSecret"

Alternatively, you can provide the credentials as part of your `autopkg` command with the following flags:

    autopkg run SomeRecipe.jamf --key JSS_URL="https://my.jamfcloud.com" --key API_USERNAME=myusername --key API_PASSWORD="myVerySecretSecret"

If using API Roles and Clients, the following variables are used to identify the API Client credentials:

- `CLIENT_ID`
- `CLIENT_SECRET`

To add these to your AutoPkg preferences, run the following commands:

    defaults write com.github.autopkg CLIENT_ID SomeVeryLongStringThatRepresentsThisClientID
    defaults write com.github.autopkg CLIENT_SECRET SomeVeryLongStringThatRepresentsThisClientIDsSecret

Alternatively, you can provide the credentials as part of your `autopkg` command with the following flag:

    autopkg run SomeRecipe.jamf --key JSS_URL="https://my.jamfcloud.com" --key CLIENT_ID=SomeVeryLongStringThatRepresentsThisClientID --key CLIENT_SECRET=SomeVeryLongStringThatRepresentsThisClientIDsSecret

If the credentials have already been added to the Keychain, you can omit the credentials, as they will be obtained from the Keychain:

autopkg run SomeRecipe.jamf --key JSS_URL="https://my.jamfcloud.com"

> Note: `JamfUploader` determines whether the credential supplied is an account name or an API Client ID by checking if it is in the form of a version 4 UUID. So do not use version 4 UUIDs as account names for your API credentials!

### Jamf Platform API

To determine the tenant, the following values are required:

- `PLATFORM_API_REGION`
- `PLATFORM_API_TENANT_ID`

To add these to your AutoPkg preferences, run the following commands:

    defaults write com.github.autopkg PLATFORM_API_REGION us|eu|apac
    defaults write com.github.autopkg PLATFORM_API_TENANT_ID EnterYourTenantIDHere

To determine which API integration is used, the following values are also required:

- `CLIENT_ID`
- `CLIENT_SECRET`

To add these to your AutoPkg preferences, run the following commands:

    defaults write com.github.autopkg CLIENT_ID SomeVeryLongStringThatRepresentsThisClientID
    defaults write com.github.autopkg CLIENT_SECRET SomeVeryLongStringThatRepresentsThisClientIDsSecret

Alternatively, you can provide the credentials as part of your `autopkg` command with the following flag:

    autopkg run SomeRecipe.jamf --key PLATFORM_API_REGION=eu --key PLATFORM_API_TENANT_ID=EnterYourTenantIDHere --key CLIENT_ID=SomeVeryLongStringThatRepresentsThisClientID --key CLIENT_SECRET=SomeVeryLongStringThatRepresentsThisClientIDsSecret

If the credentials have already been added to the Keychain, you can omit the Client Secret, as it will be obtained from the Keychain:

    autopkg run SomeRecipe.jamf --key PLATFORM_API_REGION=eu --key PLATFORM_API_TENANT_ID=EnterYourTenantIDHere --key CLIENT_ID=SomeVeryLongStringThatRepresentsThisClientID

### jamf-cli Profile

If you have installed [jamf-cli](https://github.com/Jamf-Concepts/jamf-cli), you can provide a `jamf-cli` profile name from which the required authentication credentials are obtained. This can either be credentials for Jamf Platform or for oauth2 (Jamf Pro API) - the correct method will be determined from the profile details obtained.

To provide the jamf-cli profile name, the following key is used:

- `JAMF_CLI_PROFILE`

To add these to your AutoPkg preferences, run the following commands:

    defaults write com.github.autopkg JAMF_CLI_PROFILE <profile_name>

Alternatively, you can provide the credentials as part of your `autopkg` command with the following flag:

    autopkg run SomeRecipe.jamf --key JAMF_CLI_PROFILE=<profile_name>

### Additional credentials for uploading packages to FileShare Distribution Points

If you are using an SMB Fileshare Distribution Point, you should additionally provide the following keys:

- `SMB_URL` - this must be the full URL including share name, e.g. `smb://my.dp.server.com/JPShare`.
- `SMB_USERNAME`
- `SMB_PASSWORD`

For example:

    defaults write com.github.autopkg SMB_URL "smb://myjamfdp.com/JPShare"
    defaults write com.github.autopkg SMB_USERNAME jamfuser
    defaults write com.github.autopkg SMB_PASSWORD AVerySecretThing456

These can alternatively be provided via command line arguments.

