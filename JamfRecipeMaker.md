See [JamfRecipeMaker - Blog Post](https://grahamrpugh.com/2022/05/03/jamf-recipe-maker.html) for details.

Note that this processor requires additional python modules from those supplied by the stock AutoPkg python distribution. Specifically, it requires the `ruamel.yaml` module. In turn, this requires up-to-date versions of the following modules:

* `setuptools`
* `wheel`
* `importlib-metadata`

The processor attempts to handle the import of these modules automatically, but if you get any failures/errors, you can do it yourself using the following commands:

* First, ensure that `pip` is installed:

```bash
/usr/local/autopkg/python -m ensurepip
```

* Now, run pip to install or upgrade the necessary python modules:

```bash
/usr/local/autopkg/python -m install -U pip importlib-metadata setuptools wheel ruamel.yaml
```

You should now be able to use the `JamfRecipeMaker` processor.
