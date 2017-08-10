### OBIB release process

1. Merge development version of OBIB 

The OBIB development OWL files are in biobanking/ontology repository under src. Merged obi_dev.owl with all its imported OWL files. 

2. Run script to generate inferred is-a axioms and obtain obib.owl which in merged obib owl file with inferred axioms

3. Review the obib.owl

4. Fix known issue
     .. clean up multiple labels and definitions of IAO_0000115 (definition) (caused by imports, IAO:definition from different versions of IAO used by different ontologies)

5. Edit ontology metadata in obib.owl 
     .. Add ontology version IRI following OBO Foundry policy in the format: http://purl.obolibrary.org/obo/yyyy-mm-dd/obib.owl
     .. Add any information associated with this release

6. Go through Github release process
     .. Click 'release' at top menu bar at biobanking/ontology page (https://github.com/biobanking/ontology) or go to page: https://github.com/biobanking/ontology/releases 
     .. Click 'draft a new release' button on the release page
     .. Fill the release associated information in the form 
         a. Provide the release date in the format yyyymmdd as tag version
         b. Provide release title
         c. Provide release notes (can be edited later)
     .. Check "This is a pre-release" when we consider it is a release candidate for review
     .. Click "Publish release"
     .. When we decide to make the official release, go to the release page and uncheck "This is a pre-release".

7. Add PURL for new release
     .. Go to OBIB purl configuration file on oboFoundry purl repository:
https://github.com/OBOFoundry/purl.obolibrary.org/blob/master/config/obib.yml
     .. Point obib.owl to location of the latest release file
     .. Add version IRI to the latest release file

8. The latest release will be uploaded automatically to the ontoBee and Bioportal
     .. The ontobee server loads new version of ontology every weekend
     .. The bioportal will add index to the new ontology. Generally, it will take about 1 week for making a new ontology ready to show on the site. 
