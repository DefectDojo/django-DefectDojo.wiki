The steps to create a new importer are as follows.

1. The importers are located in the [django-DefectDojo/dojo/tools](https://github.com/DefectDojo/django-DefectDojo/tree/master/dojo/tools). If the scanner is a dynamic scanner then copy the [Zap folder](https://github.com/DefectDojo/django-DefectDojo/tree/master/dojo/tools/zap) and rename it to the scanner name or if the scanner is static then copy the [Checkmarx](https://github.com/DefectDojo/django-DefectDojo/tree/master/dojo/tools/checkmarx) folder and rename it. 
2. Modify the class name in [parser.py](https://github.com/DefectDojo/django-DefectDojo/blob/master/dojo/tools/zap/parser.py#L18) and modify the parser to match the scanner file type and map the fields to DefectDojo's [Finding model](https://github.com/DefectDojo/django-DefectDojo/blob/master/dojo/tools/zap/parser.py#L68).
3. Import the module and add the class name to [factory.py](https://github.com/DefectDojo/django-DefectDojo/blob/master/dojo/tools/factory.py). 
4. Add the scanner to the class [ImportScanForm](https://github.com/DefectDojo/django-DefectDojo/blob/master/dojo/forms.py#L227) in forms.py.
5. Add the new scanner importer to the [template](https://github.com/DefectDojo/django-DefectDojo/blob/master/dojo/templates/dojo/import_scan_results.html#L27).
6. Finally add the new importer to the [test type](https://github.com/DefectDojo/django-DefectDojo/blob/master/dojo/fixtures/test_type.json) for new installations.
