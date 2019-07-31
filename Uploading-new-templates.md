## 1. Upload to OSF

```
export OSF_PASSWORD='<some-password>'
for i in tpl-MNI152NLin6Asym/*_atlas-*; do osf upload $i $i; done;
```

If overwriting files, use ``-f``.

This can be in parallel, e.g.:

```
ls tpl-MNI152NLin6Asym/*_atlas-Schaefer*.nii.gz | parallel -j8 'osf upload {} {}'
```

## 2. Generate Datalad URLs
```Python
from pathlib import Path
from datalad_osf.utils import url_from_key, json_from_url, get_osf_recursive, osf_to_csv
key = 'ue5gx' # templateflow dataset
subset = 'tpl-MNI152NLin6Asym'

toplevel = json_from_url(url_from_key(key))
for folder in toplevel['data']:
    if folder['attributes']['name'] == subset:
        url = folder['links']['move']
        break

data = json_from_url(url)
hits = ['name,link']
for item in data['data']:
    name = item['attributes']['name']
    ext = ''.join(Path(name).suffixes)
    if 'atlas-HO' in name and '.nii' in ext:
        print(item)
        link = item['links']['download']
        path = item['attributes']['materialized']
        hits.append(','.join((name, link)))
Path('ho.csv').write_text('\n'.join(hits))
```

When there are different cohorts, please use:

```Python
from pathlib import Path
from datalad_osf.utils import url_from_key, json_from_url, get_osf_recursive, osf_to_csv
key = 'ue5gx' # templateflow dataset
subset = 'tpl-UNCInfant'

toplevel = json_from_url(url_from_key(key))
for folder in toplevel['data']:
    if folder['attributes']['name'] == subset:
        url = folder['links']['move']
        break

data = json_from_url(url)
hits = ['name,link']
for item in data['data']:
    if item['attributes']['kind'] == 'folder':
        subdata = json_from_url(item['links']['move'])
        for subitem in subdata['data']:
            if subitem['attributes']['kind'] == 'file':
                name = subitem['attributes']['name']
                print(name)
                ext = ''.join(Path(name).suffixes)
                if '.nii' in ext:
                    link = subitem['links']['download']
                    path = subitem['attributes']['materialized']
                    hits.append(','.join((name, link)))
Path('uncinfant.csv').write_text('\n'.join(hits))
```


## 3. Add to datalad:

```
cd tpl-MNI152NLin6Asym
mv *_atlas-HO*.nii.gz ~/tmp/
datalad addurls ../ho.csv '{link}' '{name}' --message 'Add Harvard-Oxford files'
datalad add --to-git tpl-MNI152NLin6Asym_atlas-HO*.tsv
datalad save -m 'Added Harvard-Oxford atlas'
datalad publish

cd ..
datalad save -m 'Updated tpl-MNI152NLin6Asym with HO atlas'
datalad publish
```

## 4. Export to S3 (git-annex)
```
git annex export master --to public-s3
```