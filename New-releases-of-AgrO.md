To make new releases for the Agronomy Ontology, you must have write access to push the changes on the main repo. In general, the release process involves refreshing the imported ontologies, followed by updating the the main ontology file. 
All the instructions are stored as recipes in a Makefile in src/ontology.


### Remove all existing imports 
*_usually run once on new systems_
```
touch src/ontology/imports/*.owl
```

### Imports all required/listed Ontologies listed within Makefile (src/ontology/Makefile)
```
make all
```

### Removes {ontology}-edit.owl file
```
touch src/ontology/agro-edit.owl
```

### Create the src agro file and copy to repo base
```
make agro.owl
make release
```