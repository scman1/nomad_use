# Using NOMAD to annotate DFT files

- **Nomad tutorial**: The python files are examples directly from (NOMAD)[https://fairmat-nfdi.github.io/nomad-simulations/tutorials/standalone_schema_tutorial/] (ex_*.py). 
- **Orca Parse example**: There are other two python files which show how an orca example is parsed (run_nomad_parse.py and convert_to_json_ld.py). 
- **Jupyter Examples**: The jupyter notebooks show the code interactively for different DFT codes. This includes using nomad for getting the formula from the system data in the outputs (generating: Hill, Hill Reduced and IUPAC).
    - nomad_use.ipynb: the same code as the orca parse example. 
    - nomad_use_gaussian.ipynb: parsing a gaussian output.
    - nomad_use_qe.ipynb: parsing a Quantum Expresso outputs.

## Next steps

Organise additional metadata and add it to the nomad output. 
Determine which additional context metadata could be added.

 - InChI/InChIKey: to identify the records.
 - SMILES: to simplify interoperability.
 - Custom name: use lab/group naming conventions.
 - Description: text description of the system(s) being generated and their purpose.
 - Highlight used: Allow creating list/table of used results for linking to published results (InChI + Smiles + file name).
 - Researcher(s) name: name the user(s) that run the simulations and selected which data to publish.
 
These issues are actively being discussed for the DFT Data working group of the UK Calalysis Data Repository.

We need to prepare for creating a community for publishing data on the PSDI invenio repository. Aileen and Andrew gave us a basic guide about the essential data and which parts can be customised to support the DFT community.


## Setup
The file requirements.txt can be used to restore the files needed to run the examples and the notebook
```
python -m venv .venv

#Linux
source .venv/bin/activate
#Windows
.venv\Scripts\activate

pip install -r requirements.txt
```
