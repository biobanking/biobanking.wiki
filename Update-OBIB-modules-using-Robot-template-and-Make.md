1. Update the local git repository

2. Update module templates that is under /src/templates 

3. Run `make modules`, it will generate the OWL file if any module templates updated using Robot tool.
<br>Note: Generally it will automatically identify which template has been changed and only regenerate that module OWL file

4. Run `make -B modules`, it will force to generate all module OWL files using Robot tool.

5. Run `git diff` to check new generated OWL files under /src/modules/ to make sure the changes are correct before commit to the github repository

Notes: current OBIB only has 'obsolete' module.