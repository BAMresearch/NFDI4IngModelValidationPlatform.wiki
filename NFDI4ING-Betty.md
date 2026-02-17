
* [ROCrate for ELN export (openBIS)](https://researchobjectschema.github.io/ro-crate-schema-web/)
* https://github.com/trungleduc/jupyterview


## next 2025-11-06
* Testing
* Validation of ROCrates
* Decision on Snakemake vs. nextflow
* additional benchmarks (validation, interactions with Alex)
* Interface for user groups (result consumer, tool developer, benchmark developer) - python package for result and tool developer?)
* Community outreach
* parameter mapping https://www.researchobject.org/workflow-run-crate/cwl_param_mapping

Minutes and task from the meetings
## 2025-11-06
* General
  * sharepoint
* Divyansh
  * adding software tool with version number (input files), 
  * discussion on howto reference the software tool with a URI
  * add reference to the MathmodDB
  * Documentation of howto add a benchmark
* Philipp
  * Julia implementation of plate with a hole (either nextflow, or snakemake, or both)
* Bernd
  * Integration of jupyter notebook with Markdown to couple documentation and execution of notebooks 
  * Benchmark implementation of rotating cylinders
  * Documentation of howto add a benchmark (together with Divynash)
* Mahdi
  * Comparison of concepts in snakemake and nextflow provenance
  * ROhub uploading/downloading
  * provenance information in named graph only?
* All
  * Test concept (what should we test, on what level of detail, what is the requirement on external APIs (such as ROhub, jupyterhub)
  * what is the interface to users (result users, tool developer, benchmark developer) - python package
  * one tool/benchmark per ROCrate


## next 2025-10-07
* [datacite](https://datacite.readthedocs.io/en/latest/) has an api from jupyter to download research object
* versioning of data in a doi might allow to only use the latest results and invalidate old ones, but there is the alternative to use a handle rather than a permanent DOI (then datacite does not work, since it requires a DOI, a handle registration is then related to the actual repository used such as radar and darus)
* additional metadata field could be introduced to define the maturity level (e.g. benchmarks creation/development updating-version final
* options for the repository
  * [zenodo](https://zenodo.org/), option to [register a doi on a git repo](https://help.zenodo.org/docs/github/enable-repository/)
  * [radar](https://www.radar-service.eu/radar/de/home)
  * [darus](https://www.izus.uni-stuttgart.de/fokus/darus/), python interfaces e.g. [here](https://guides.dataverse.org/en/latest/api/client-libraries.html#python)
* https://github.com/BioDT/pydidit
* [ProvStor](https://github.com/crs4/provenance-storage) For querying many RO-Crates
* Loads RO-Crate JSON-LD into Fuseki Triple store (for SPARQL), and the ZIP of RO-Crate into MinIO/S3
* https://elixir-europe.org/services/openebench may also be of interest for benchmarking
* dashboard over RO-Crates using [Sampo-UI](https://seco.cs.aalto.fi/tools/sampo-ui/)

## 2025-07-10
* [OpenFOAM Benchmark Case](https://www.openfoam.com/documentation/guides/latest/doc/verification-validation-rotating-cylinders-2d.html)
* [SmartSim Orchestrator Software](https://github.com/CrayLabs/SmartSim) - similar to NextFlow?
* [nextflow workflow](https://github.com/BAMresearch/NFDI4IngModelValidationPlatform/tree/10-creation-of-nextflow-workflow) implemented
* goal is to use the workflow ROCrate discussed [here](https://www.researchobject.org/workflow-run-crate/)
* meeting with MARDI, their plan is to describe the model (plate with a hole) in the MathModDB or MathAlgoDB such that we can reference that
* [another collection of workflow also based on the RO-Crate](https://wfcommons.org/) discussed [here](https://www.nature.com/articles/s41597-025-04786-3)
* [„analyzer”](https://docs.wfcommons.org/en/latest/analyzing_instances.html) for converting the log of different wf system (i.e. nextflow) to the standardized workflow format
* implementation of [snakemake plugin](https://github.com/M-Jafarkhani/snakemake-report-plugin-metadata4ing) based on the [metadata4ing ontology](https://nfdi4ing.pages.rwth-aachen.de/metadata4ing/metadata4ing/)

next steps
BAM
* integration of the [plugin](https://github.com/nextflow-io/nf-prov) for provenance tracking
* updating the documentation  

## 2025-06-12
* snakemake branch for WorkflowROCrate  is [here](https://github.com/UoMResearchIT/ro-crate_snakemake_tooling/tree/feat/process-rocrate) with the corresponding [issue](https://github.com/UoMResearchIT/ro-crate_snakemake_tooling/issues/1#issuecomment-2966078833)
