The following processors rely on XML template files in addition to any required variables:

* JamfComputerGroupUploader
* JamfPolicyUploader
* JamfPatchUploader
* JamfComputerProfileUploader
* JamfMacAppUploader

An easy way to create a new template is to create an object in the Jamf Pro GUI, and then download it using the API.

## How to download an API object

One way to download an API object is from the command line. To download an object, you first need to generate a Bearer Token. Use the following command to obtain a Bearer Token. You can use the same account username and password that you are using with JamfUploader.

```bash
curl --request POST --user username:password --silent https://server.name.here/api/v1/auth/token | plutil -extract token raw –
```
_(Source: [Der Flounder](https://derflounder.wordpress.com/category/jamf-pro-classic-api/))_

Once you have the token, you can obtain an API item with the following command. You will need to substitute your Jamf Pro URL, the BEARER_TOKEN, the API_OBJECT_TYPE and supply the ID of the item you want to download:

```bash
curl --request GET --silent --header "authorization: Bearer BEARER_TOKEN" --header 'Accept: application/xml' https://server.name.here/JSSResource/API_OBJECT_TYPE/id/SOME_ID" --output "/path/to/APIFile.xml"
```

The appropriate object types are as follows:

| Processor                   | API_OBJECT_TYPE          |
|:---------------------------:|:------------------------:|
| JamfComputerGroupUploader   | computergroups           |
| JamfPolicyUploader          | policies                 |
| JamfPatchUploader           | patchpolicies            |
| JamfComputerProfileUploader | osxconfigurationprofiles |
| JamfMacAppUploader          | macapplications          |

Example:

```bash
curl --request GET --header "authorization: Bearer eyJhbGciO..SHORTENEDFORCLARITY..fB1jDlpQcs_ZY" --header 'Accept: application/xml' https://server.name.here/JSSResource/policies/id/32" --output "~/Downloads/Policy32APIFile.xml"
```

