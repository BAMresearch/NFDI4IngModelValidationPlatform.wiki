Minutes and task from the meetings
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
