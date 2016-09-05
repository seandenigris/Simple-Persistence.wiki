# Motivation
Say we have a project that can be used on its own, and also would be useful as a library supporting another project. Depending on which way we are using it, we may want to save/restore differently or to a different location.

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