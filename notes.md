# Technical docs
https://utrechtuniversity.github.io/yoda/design/group-manager.html

## Yoda (sub)categories in iRODS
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
## Vault security
```
peter@PC051819:/mnt/c/Users/peter$ ils -A /tempZone/home/research-accept
/tempZone/home/research-accept:
        ACL - g:datamanager-itvo#tempZone:read object   g:research-accept#tempZone:own   g:read-accept#tempZone:read object
        Inheritance - Enabled
  C- /tempZone/home/research-accept/archive_this
  C- /tempZone/home/research-accept/large

peter@PC051819:/mnt/c/Users/peter$ iadmin lg datamanager-itvo
Members of group datamanager-itvo:
p.j.m.vos@vu.nl#tempZone
b.g.olivier@vu.nl#tempZone

peter@PC051819:/mnt/c/Users/peter$ iadmin lg research-accept
Members of group research-accept:
p.j.m.vos@vu.nl#tempZone
pjmvos@gmail.com#tempZone

peter@PC051819:/mnt/c/Users/peter$ ils -A /tempZone/home/vault-accept
/tempZone/home/vault-accept:
        ACL - g:vault-accept#tempZone:own   g:datamanager-itvo#tempZone:read object   g:research-accept#tempZone:read object
        Inheritance - Disabled
  C- /tempZone/home/vault-accept/archive_this[1591195518]
  C- /tempZone/home/vault-accept/archive_this[1592903555]
  C- /tempZone/home/vault-accept/archive_this[1593004621]

peter@PC051819:/mnt/c/Users/peter$ ils -A /tempZone/home/vault-accept/archive_this[1591195518]
/tempZone/home/vault-accept/archive_this[1591195518]:
        ACL - g:vault-accept#tempZone:own   g:datamanager-itvo#tempZone:read object   g:research-accept#tempZone:read object
        Inheritance - Disabled
  License.txt
        ACL - research-accept#tempZone:read object   datamanager-itvo#tempZone:read object   vault-accept#tempZone:own

  Provenance.txt
        ACL - research-accept#tempZone:read object   datamanager-itvo#tempZone:read object   vault-accept#tempZone:own

  yoda-metadata[1591195519].xml
        ACL - research-accept#tempZone:read object   datamanager-itvo#tempZone:read object   vault-accept#tempZone:own

  C- /tempZone/home/vault-accept/archive_this[1591195518]/original

peter@PC051819:/mnt/c/Users/peter$ iadmin lg vault-accept
Members of group vault-accept:
rods#tempZone
```
So in principle datamanager-itvo will always keep read access.

## Moving/renaming categories
Move `research-accept` from category _itvo_ (see above) to _surf_ in webui.

```
peter@PC051819:/mnt/c/Users/peter$ ils -A /tempZone/home/research-accept
/tempZone/home/research-accept:
        ACL - g:datamanager-surf#tempZone:read object   g:research-accept#tempZone:own   g:read-accept#tempZone:read object
        Inheritance - Enabled
  C- /tempZone/home/research-accept/archive_this
  C- /tempZone/home/research-accept/large

peter@PC051819:/mnt/c/Users/peter$ ils -A /tempZone/home/vault-accept/archive_this[1591195518]
/tempZone/home/vault-accept/archive_this[1591195518]:
        ACL - g:vault-accept#tempZone:own   g:datamanager-surf#tempZone:read object   g:research-accept#tempZone:read object
        Inheritance - Disabled
  License.txt
        ACL - research-accept#tempZone:read object   datamanager-surf#tempZone:read object   vault-accept#tempZone:own

  Provenance.txt
        ACL - research-accept#tempZone:read object   datamanager-surf#tempZone:read object   vault-accept#tempZone:own

  yoda-metadata[1591195519].xml
        ACL - research-accept#tempZone:read object   datamanager-surf#tempZone:read object   vault-accept#tempZone:own

  C- /tempZone/home/vault-accept/archive_this[1591195518]/original
```
Looks like the ACL's have changed as well. So in principle you could just move groups if a category gets orphaned (merging faculties, changed research institutions and the like).


