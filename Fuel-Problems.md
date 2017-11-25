* If the source and target images have different Fuel versions, pick an image where you can up/downgrade Fuel to a version that overlaps on both
* If all else fails, try STON. 

For example, to migrate a SimplePersistenceDB using Fuel as the backend:

In the source image:
```smalltalk
FileLocator home / 'myfile.ston' writeStreamDo: [ :s | STON put: SimplePersistenceDB repositories onStream: s ].
```
And then in the target image:
```smalltalk
FileLocator home / 'Downloads' / 'mu.ston' readStreamDo: [ :s | SimplePersistenceDB restoreRepositories: (STON fromStream: s) ].
```