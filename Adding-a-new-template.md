## DataLad Create a new dataset


## Add a public-S3 special remote to git-annex
```
git annex initremote public-s3 type=S3 encryption=none public=yes bucket=templateflow exporttree=yes fileprefix=tpl-MNIPediatricAsym/
```