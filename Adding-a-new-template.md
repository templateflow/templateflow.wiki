## DataLad Create a new dataset
```
datalad create -d . -D "UNC Infant 0-1-2 Atlases" tpl-UNCInfant
```

Then, add a github sibling:
```
cd tpl-UNCInfant
datalad create-sibling-github --github-organization templateflow --github-login $USER --access-protocol ssh tpl-UNCInfant
```
Finally, update the `.gitmodules` and point the new submodule to the github repo:

```
vim ../.gitmodules
```
Should show something like:

```
[submodule "tpl-UNCInfant"]
        path = tpl-UNCInfant
        url = https://github.com/templateflow/tpl-UNCInfant
```

Finally, save and publish:
```
datalad save -m "fix(submodules): set the github repo url for new template ``tpl-UNCInfant``"
datalad publish
```


## Add a public-S3 special remote to git-annex
```
git annex initremote public-s3 type=S3 encryption=none public=yes bucket=templateflow exporttree=yes fileprefix=tpl-MNIPediatricAsym/
```