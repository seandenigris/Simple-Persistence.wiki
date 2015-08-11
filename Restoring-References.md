Sometimes, if parts of an object graph are saved split between multiple SimplePersistence DBs, references can be broken and become copies. To restore the references, adapt the following script to your domain:
```
map := Dictionary new.
RlEmail allInstances do: [ :e |
	map
		at: e file basename
		ifPresent: [ :v | v add: e ]
		ifAbsent: [ 
			map
				at: e file basename
				put: (OrderedCollection new
					add: e;
					yourself) ] ].
map collect: [ :col |
	| canonical rest |
	canonical := col detect: [ :e | e originalFile isNotNil ].
	rest := col copyWithout: canonical.
	rest do: [ :e | e becomeForward: canonical ] ]
```
Then you can confirm that the copies were merged with something like:
```
10 timesRepeat: [ Smalltalk garbageCollect ].
RlEmail allInstances.
```