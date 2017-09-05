# Motivation
Say we have a project that can be used on its own, and also would be useful as a library supporting another project. When being used as a library, the "main" project might want to set up persistence for this depedent project in a different way (e.g. save the data in a different location, or include the data as part of a larger object graph).

# Solution
Before any libraries using SimplePersistence are loaded, evaluate `SpFileDatabase mainProjectName: aString`. A good place to do this might be as a Metacello post-load DoIt for the SimplePersistence baseline/configuration e.g.:
```smalltalk
	spec baseline: 'SimplePersistence' with: [
		spec
			repository: 'github://seandenigris/Simple-Persistence:master/repository';
			postLoadDoIt: #setUpSimplePersistence ]
```
where
```smalltalk
BaselineOfMyProject>>#setUpSimplePersistence
	SpFileDatabase mainProjectName: (self class name allButFirst: 'BaselineOf' size)
```

Secondly, in your SpFileDatabaseSubclass class>>#initialize, send #setUp instead of explicitly setting up persistence. This will auto-detect if it is the "main project" or in "library mode".