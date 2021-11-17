## Getting Started

### Installation and Setup

1. Create virtual environment for your project: `python3 -m venv projectfolder` and move to the directory `cd projectfolder/`
2. Clone repository into src directory: `git clone git@github.com:UCF/Search-Service-Django.git src` and move to the directory `cd src/`
3. Activate virtual environment: `source ../bin/activate`
4. Install requirements: `pip install -r requirements.txt`
5. Create a gulp config file: `cp gulp-config.tmpl.json gulp-config.json`, then modify as necessary
6. Install the required npm packages: `npm install`
7. Make sure the default artifacts are created: `gulp default`
8. Create a settings_local.py file: `cp settings_local.tmpl.py settings_local.py`, then modify as necessary
9. Run the deployment steps: `python manage.py deploy`. This command is the equivelent of running the following individual commands:
    a. `python manage.py migrate`
    b. `python manage.py collectstatic -l`
10. Run the local server to debug and test: `python manage.py runserver`

### Import Initial Data

#### Load Fixtures

1. CIPs: `python manage.py loaddata cip`
2. SOCs: `python manage.py loaddata soc`
3. Program college and tuition overrides: `python manage.py loaddata programs`

#### Run program importers

1. Import programs from APIM
    1. Command: `python manage.py import-programs`
    2. Requirements:
        - URL of APIM feed of all active programs
2. Import undergraduate catalog data:
    1. Command: `python manage.py import-catalog-data`
    2. Requirements:
        - Acalog API path
        - Acalog API key
        - Undergraduate catalog ID
3. Import graduate catalog data:
    1. Command: `python manage.py import-catalog-data --graduate=True`
    2. Requirements:
        - Acalog API path
        - Acalog API key
        - Graduate catalog ID
4. Import tuition data:
    1. Command: `python manage.py import-tuition`
    2. Requirements:
        - URL of the tuition JSON feed, provided by Student Accounts
5. Import Classification of Instructional Program (CIP) Codes:
    1. Download the CIP codes from the [NCES website](https://nces.ed.gov/ipeds/cipcode/default.aspx?y=56). Press search with the search box empty, and then download the CSV on the next page. **Do not modify the CSV**.
    2. Command: `python manage.py import-cip filename.csv --cip-version=[2010,2020]`. Adjust the CIP Version based on what you're importing.
6. Import occupational codes (SOCs) and map them to CIPs:
    1. Command: python manage.py import-soc
    2. Requirements:
        - CSV file of SOC codes + CIP code mappings, acquired from the [NCES website](https://nces.ed.gov/ipeds/cipcode/resources.aspx?y=55) ("look for SOC to CIP Crosswalk"). Choose the "CIP-SOC" sheet in the excel file, rename the headings to: `CIP Code` , `CIP Title`, `SOC Code` and `SOC Title` and save the sheet as a CSV.
7. Import program outcome data (using FETPIP data set from IKM):
    1. Command: `python manage.py import-program-outcome-data`
    2. Requirements:
        - FETPIP data export from IKM, via an information request. Information request must be performed manually on a yearly basis. See https://ikm.ucf.edu/information-requests/. Excel file provided by IKM must be sanitized manually to:
            1. Remove information not specific to UCF (“School” column value !== “UCF”)
            2. Move CIPs from the “Program” column to a new, separate column, named “CIP”.
            3. Add a dot “.” separator after the 2nd digit of all CIPs
            4. Export to CSV
8. Import Bureau of Labor Statistics (BLS) employment projection data for programs:
    1. Command: `python manage.py import-projection-data`
    2. Requirements:
        - CSV file of BLS employment projection data, which can be downloaded [from the BLS website](https://data.bls.gov/projections/occupationProj). All the columns right of "Occupational Openings" can be removed, and the columns renamed to `title`, `code`, `begin`, `end`, `change`, `change_perc` and `openings`.
9. Run teledata importers
    1. Import all teledata:
    2. Requirements:
        - Must be run from a machine with permissions to access our teledata staging table

For more information on importers, browse through the [Importer Documentation](/Importers) page.

