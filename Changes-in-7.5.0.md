WIP

# Allow explicit index filenames for P2 repositories

```
# reference a p2 repository with a given index file name
eclipse.p2.repository.4.40: \
    aQute.bnd.repository.p2.provider.P2Repository; \
        name     = 'Eclipse P2 Platform 4.40'; \
        url      = 'https://download.eclipse.org/eclipse/updates/4.40'; \
        location = '${.}/eclipse_4.40_platform_p2.index.xml.gz'

# re-use (and checkin) the created index from above to avoid future parsing time
eclipse.osgi.repository.4.40: \
    aQute.bnd.repository.osgi.OSGiRepository; \
        name      = 'Eclipse Platform 4.40'; \
        locations = '${fileuri;${.}/eclipse_4.40_platform_p2.index.xml.gz/index.xml.gz}'
```