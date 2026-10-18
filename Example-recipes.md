I have published some example/reference `.jamf` recipes at [grahampugh-recipes:Jamf_Recipes](https://github.com/autopkg/grahampugh-recipes/tree/main/Jamf_Recipes). To try out these recipes, don't forget to add this repo to your AutoPkg repo-list:

    autopkg repo-add grahampugh-recipes

Then you can try out a recipe, for example the Firefox recipe:

    autopkg make-override Firefox.jamf
    autopkg run -v Firefox.jamf

I encourage you to try verbose runs (`-vv`) and very verbose runs (`-vvv`) to see the extent of output that is made available for debugging.

Example recipes involving scripts and profiles can also be found at [autopkg/grahampugh-recipes:Jamf_Script_Recipes](https://github.com/autopkg/grahampugh-recipes/tree/main/Jamf_Script_Recipes) and [grahampugh/recipes-yaml:Jamf_Profile_Recipes](https://github.com/autopkg/grahampugh-recipes/tree/main/Jamf_Profile_Recipes) respectively. The templates are all found in [autopkg/grahampugh-recipes:Jamf_Templates](https://github.com/autopkg/grahampugh-recipes/tree/main/Jamf_Templates).

