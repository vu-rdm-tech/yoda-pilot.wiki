# Techinical docs
https://utrechtuniversity.github.io/yoda/design/group-manager.html

# Yoda (sub)categories in iRODS
Are stored in the corresponding iRODS group. So for `/{rodsZone}/home/research-itvo`

```
peter@PC051819:/mnt/c/Users/peter$ imeta ls -u research-itvo
AVUs defined for user research-itvo#tempZone:
attribute: org_storage_data_month08
value: ["surf","Standard","0"]
units:
----
attribute: org_storage_data_month10
value: ["surf","Standard","0"]
units:
----
attribute: data_classification
value: basic
units:
----
attribute: org_storage_data_month06
value: ["surf","Standard","0"]
units:
----
attribute: subcategory
value: accept2
units:
----
attribute: org_storage_data_month11
value: ["itvo","Standard","1508"]
units:
----
attribute: category
value: itvo
units:
----
attribute: org_storage_data_month09
value: ["surf","Standard","0"]
units:
----
attribute: org_storage_data_month07
value: ["surf","Standard","0"]
units:
----
attribute: description
value: .
units:
----
attribute: manager
value: p.j.m.vos@vu.nl#tempZone
units:
```