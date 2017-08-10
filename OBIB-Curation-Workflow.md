1. All curators of OBIB (currently Chris S., Jie, Mathias, Mark) can edit the development version (I think that changing something in a development version should be handled pretty liberally, since we still can ensure that we all agree on the representation once we make a release).

2. Edits should be made to the ontodog and ontofox files for imports. Edits should be made to obib_dev.owl for adding/ editing OBIB terms.

3. No changes are pushed without running a reasoner before pushing 

4. For term requests there is always an issue tracker item (can be individual or bulk) (I would hold that the mapping we now do is bulk, even though the bulk might be very small).

5. For each change made in the ontology there is a commit (Example: https://github.com/OOSTT/OOSTT/commits/master) 

6. If the edit was prompted by an issue tracker item, the curator will add all commit numbers to that issue.

7. To avoid parallel evolution of files, the curators send an e-mail to the co-curators when they start working on the development file (checking out, similar to OBI).

8. New release versions and their content will be discussed by the OBIB community on an OBIB call. Anyone is free to request a new release.

### Structure of OBIB ontology

* The OBIB ontology source code is located in the 'ontology' repository (https://github.com/biobanking/ontology) under src directory

* The files under the ontology/src directory:
   * **obib_dev.owl**: development version OBIB file including OBIB terms only and import several OWL files 
   * **imports** directory: OWL files imported in obib_dev.owl
      * **import_OBI_subset.owl**: terms imported from OBI, generated using ontoDog tool
      * **import_OBO.owl**: terms imported from OBO Foundry ontologies, generated using ontoFox tool
      * **externalByhand.owl**: terms imported from external ontologies manually
      * **import_BBRB.owl**: OBIB terms added on the request of BBRB
   * **external** directory: ontoDog and ontoFox input files, used to generate import_OBI_subset.owl and import_OBO.owl,  respectively. 
