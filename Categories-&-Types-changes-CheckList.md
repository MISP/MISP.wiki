For any change in the Categories and Types please follow this procedure.

- edit `app/Model/Attribute.php` in [MISP](https://github.com/MISP/MISP)
- edit `pymisp/data/describeTypes.json` in [PyMISP](https://github.com/MISP/PyMISP)
- edit `misp-core-format/raw.md` in [misp-rfc](https://github.com/MISP/misp-rfc)
- edit `_pages/datamodels.md` in [misp-website](https://github.com/MISP/misp-website)
- edit `categories-and-types/README.md` in [misp-book](https://github.com/MISP/misp-book)

# Automation of the process (proposal)

As the origin of the Categories and Types list is from MISP core software, a Python script could do the job to:

- Parse the JSON file by connecting to a MISP instance
- Generate the list in Markdown format for the website and misp-book (quite similar)
- Generate the output in Markdown for the RFC
- Push the JSON file to PyMISP directory
