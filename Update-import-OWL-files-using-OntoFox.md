1. Update the local git repository

2. Update the Ontofox input files that is under /src/ontoFox_input 

3. Run `make imports`, it will generate the OWL file if any ontoFox input file(s) updated using OntoFox and make the base file to reduce inconsistency 
<br>Note: Generally it will automatically identify which OntoFox input file has been changed and only update that import OWL file

4. Run `make -B imports`, it will force to generate all import OWL files based on the OntoFox input files no matter they have been changed or not. 

5. The import_UO_instance.owl cannot be regenerated using make imports, since the UO defined some terms as both classes and instances. Some edits need to be made manually as follow:
* replace 'owl:Class' by 'owl:NamedIndividual' of imported terms (not their parent classes)
* replace 'rdfs:subClassOf' by 'rdf:type'
<br>Note: The OWL file may look weird after replacement, better open in the Protege and save it for making nice format OWL file.

6. Run `git diff` to check new generated OWL files under /src/imports/ to make sure the changes are correct before commit to the github repository