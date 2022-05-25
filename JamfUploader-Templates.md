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

Once you have the token, you can obtain an API item with the following command. You will need to substitute your Jamf Pro URL, the `BEARER_TOKEN`, the `API_OBJECT_TYPE` and supply the `ID` of the item you want to download:

```bash
curl --request GET --silent --header "authorization: Bearer BEARER_TOKEN" --header 'Accept: application/xml' https://server.name.here/JSSResource/API_OBJECT_TYPE/id/SOME_ID" --output "/path/to/APIFile.xml"
```

The appropriate object types are as follows:

| Processor                   | API_OBJECT_TYPE          |
|:----------------------------|:-------------------------|
| JamfComputerGroupUploader   | computergroups           |
| JamfPolicyUploader          | policies                 |
| JamfPatchUploader           | patchpolicies            |
| JamfComputerProfileUploader | osxconfigurationprofiles |
| JamfMacAppUploader          | macapplications          |

Example:

```bash
curl --request GET --header "authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJhdXRoZW50aWNhdGVkLWFwcCI6IkdFTkVSSUMiLCJhdXRoZW50aWNhdGlvbi10eXBlIjoiSlNTIiwiZ3JvdXBzIjpbXSwic3ViamVjdC10eXBlIjoiSlNTX1VTRVJfSUQiLCJ0b2tlbi11dWlkIjoiYzE2NGU3NTAtNDNkNC00NDA2LThiMTMtZmYzNTg1MDQ5ZWYwIiwibGRhcC1zZXJ2ZXItaWQiOi0xLCJzdWIiOiIxIiwiZXhwIjoxNjUzNTA2ODEzfQ.WwmLRPchtl9q2C3uVpdj6I0Az5Iz_hfB1jDlpQcs_ZY" --header 'Accept: application/xml' https://jssimporter.jamfcloud.com/JSSResource/policies/id/133 | xmllint - > "~/Downloads/Policy133APIFile.xml"
```

## How to convert a downloaded API object file into a template

Converting a downloaded API object file into a template involves three stages:

* Remove all `id` keys
* Remove unnecessary sections
* Replace unique names with variables

Editing the XML is a lot easier if you use `xmllint` to format it. Use the following command to do this:

```bash
xmllint --format "/path/to/APIFile.xml" > "/path/to/FormattedAPIFile.xml"
```

[Click here](https://gist.github.com/grahampugh/dec74b7f7608b09e3206773e083047eb) for an example downloaded Policy XML file.

### Remove `id` keys

All `id` keys need to be removed from the file. They are not necessary when uploading, and uploads will fail if they are not removed. So remove **all** `id` tags completely:

e.g. 
Before:
```xml
    <category>
      <id>2</id>
      <name>Testing</name>
    </category>
```
After:
```xml
    <category>
      <name>Testing</name>
    </category>
```
