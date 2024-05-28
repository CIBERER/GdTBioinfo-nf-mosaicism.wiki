# Implement a New Module

To implement a new module, we will follow the format defined in [nf-core](https://nf-co.re/docs/tutorials/nf-core_components/components#writing-a-new-module-reference). To complete these issues, the first step is to visit the [nf-core/modules](https://github.com/nf-core/modules) website and check if our module is already implemented.

## Module Implemented in nf-core

If we find that the module is already implemented in the nf-core repository, we can add it directly using [nf-core tools](https://github.com/nf-core/modules#using-existing-modules). Once imported into the repository, we will make a PR and can then close the issue.

> **IMPORTANT:** Ensure that the imported module has the functionality we need. Some programs, like GATK, have different modules for different functions.

It may happen that the module is implemented in nf-core but does not fully meet our needs. In this case, we will create a patch. To do this, we will import the module as usual, make the necessary changes, and follow the [patch steps](https://nf-co.re/docs/nf-core-tools/modules/patch). This way, we can update the module to new versions while preserving the changes.

## Module Not Implemented in nf-core

In this case, we will need to implement the module ourselves. The issue will indicate the program or functionality to be implemented, as well as a guide of the parameters, inputs, and outputs it should contain.

> **IMPORTANT:** The information in the issue is a guide and may be incomplete. Some modules may need to be subdivided into several modules. If this happens, create new issues for the different parts. In other cases, more parameters or inputs than those specified may be necessary. The developer is free to add any inputs or outputs deemed necessary for the correct implementation of the module. In case of doubt, consult with the project leaders.

The nf-core tools have a [template](https://nf-co.re/docs/tutorials/nf-core_components/components#writing-a-new-module-reference) that will help us in the process. Each module implements either a complete program or a specific functionality. The first step is to clone the nf-core/modules repository. Once inside the modules repository, we will run the tool.

> **IMPORTANT:** Run the tool outside of the pipeline repository. If done within our repository, not all necessary files will be generated. If asked what type of repository we are in, we must indicate `nf-core/tools` and not `pipeline`. Once the tool generates the files, we will copy all the created files to our repository.

If the program to be implemented has a single main function (e.g., fastqc), use the following syntax:

```bash
nf-core modules create . --tool fastqc
```
If the program to be implemented has multiple functionalities (e.g., GATK), use the following syntax:

```bash
nf-core modules create . --tool gatk/filter
```
If we want to create a module that executes a script, we will use the language name and a name for the script:

```bash
nf-core modules create . --tool python/formatcnvcalls
```

In both cases, a tool will run that will guide us step-by-step in generating the module.

> **IMPORTANT:** The module name will always be lowercase and without punctuation. Otherwise, we will receive a warning message and a new name proposal.

The first step the tool will take is to check if the program we want to implement is in Bioconda and/or Biocontainers. If so, it will add the corresponding reference to the files. Otherwise, it will ask us to add a Bioconda reference:

```bash 
WARNING  Could not find Conda dependency using the Anaconda API: 'cot'                                                                                                                        create.py:144
Do you want to enter a different Bioconda package name? [y/n]:
```
If the program is not yet implemented in Bioconda, we will say no and resolve this problem later.

The next step will be to enter the name of the module's author. Here we should put our GitHub username:

```bash
GitHub Username: (@author): @yocra3
```

Next, we need to introduce a tag for the process. The tag will indicate the resource needs of the program. By default, we have 3 categories that mark the memory and CPU resources (process_low, process_medium, and process_high) and one for long processes (process_long):

```bash
INFO     Provide an appropriate resource label for the process, taken from the nf-core pipeline template.                                                                                     create.py:187
         For example: process_low, process_medium, process_high, process_long                                                                                                                              
? Process resource label: process_low
```

These categories help group processes according to their resource needs. Each user can specify exactly what each label entails (e.g., how many GB of RAM or CPUs a process_medium uses) when running the pipeline.

The next step will ask how we want to manage the inputs. The tool gives us the option to generate a Groovy structure to manage the input.

```bash
INFO     Where applicable all sample-specific information e.g. 'id', 'single_end', 'read_group' MUST be provided as an input via a Groovy Map called 'meta'. This information may not be      create.py:201
         required in some instances, for example indexing reference genome files.                                                                                                                          
Will the module require a meta map of sample information? (yes/no) [y/n] (y): y
```

This structure will help us manage the sample ID and its corresponding file or files. Therefore, we will always mark yes, except if it is a step that will never have an associated sample (e.g., indexing a genome).

Next, the generated files will be listed:

```bash
INFO     Created component template: 'pac'
INFO     Created following files:
           modules/nf-core/pac/main.nf
           modules/nf-core/pac/meta.yml
           modules/nf-core/pac/environment.yml
           modules/nf-core/pac/tests/tags.yml
           modules/nf-core/pac/tests/main.nf.test   
```

> **IMPORTANT:** If only 1 file is generated (and not 5 as in the example), the tool was not run in an nf-core modules repository. You need to repeat the whole process from the beginning.

Next, we will copy all the files while maintaining the folder structure. The files in the software folder contain the code and documentation of our module. The files in the tests folder contain the tests to verify that the modules work.

We need to edit the 5 files that we copy. We have a more detailed description of each file and how to edit it in [nf-core](https://nf-co.re/docs/contributing/modules#writing-a-new-module-reference). The files have lines marked with `//TO DO` indicating the parts we need to edit.

### File modules/tool/main.nf

The `main.nf` file contains the implementation of the software we want to execute. Below are the points that need to be edited.

#### Container

If the program we want to implement is already in Bioconda and Biocontainer, this section will already be filled out, and we won't need to do anything. Otherwise, we need to encapsulate the software ourselves.

> **SUGGESTION:** If our module consists of a Python script, we can try using the Bioconda package `bioconda-utils`.

The recommendation is to create a Docker image that contains the necessary software to run the code. In this [link](https://github.com/seqeralabs/nextflow-tutorial#Docker-hands-on), you will find help on how to generate this image and upload it to DockerHub. You need to add the Dockerfile to the module's folder and activate a GitHub Action to generate the image. Once this is done, change the entire container section to:

```bash 
container user/cot:1.0.0
```

Where `user` is our DockerHub username and `1.0.0` is the image tag. Next, we will create a new issue in this repository (Issues -> New Issue) indicating that the software needs to be implemented in Bioconda and Biocontainers to allow solving the problem in the future.

#### Input

Contains the module's input data. All files that refer to the same sample (e.g., BAM, VCF, fastq...) should go in the first line, as in the template example. Other files necessary for the process (e.g., reference FASTAs) will be added in subsequent lines.

#### Output

At a minimum, we will include the two outputs from the template. A first output with a tuple containing the output file(s) and the ID, and another with the software version text. If our process generates more than one type of file, we will generate several outputs. We can use regular expressions to select files with a certain extension. This process omits input files.

> **IMPORTANT:** In the outputs section, we NEVER include files that were in the input. For example, if we implement a module to index a BAM, the input would be ID, BAM, and the output ID, BAI. To synchronize the BAM and BAI, we do it at the channel level in the workflow.

#### Script

In this section, we include the code we want to execute. Based on the example, we can see how to pass other arguments or name the files.

> **IMPORTANT:** To allow passing custom parameters to the module in the future, add ``$options.args`` within the command:
> ```bash
> runProgram input $options.args
> ```

By default, this argument can be left empty when no parameters need to be passed.

> **IMPORTANT:** If we want to implement a script of our own in a module (e.g., a Python or R script), we can put the script in the `/bin` folder of the root and call it like this:
> ```bash
> miScript.py input parametro
> ```

This practice is only recommended for modules that won't have applicability outside our pipeline. Otherwise, it is advisable to put the script code inside the module.

### File modules/tool/meta.yml

This file contains the module's documentation. It is very important to fill it out correctly so other users can use the module in the pipeline.

### File modules/tool/environment.yml

This file contains the Bioconda environment for the module. In general, no editing is needed.

### File modules/tool/tests/main.nf.test

In this file, we will add [nf-test](https://nf-co.re/docs/contributing/modules#writing-nf-test-tests) tests to test our module. This file has two sections: `when` and `then`. 
* `when` is used to specify the module's input. We have created a repository in [Zenodo](https://zenodo.org/records/11119470) with data that can be used to test the pipelines.

You can also use the test files distributed by [nf-core](https://github.com/nf-core/test-datasets/tree/modules). In the README, we can see the available files and a brief description. Keep in mind that these files have been included as minimal samples to ensure the code runs without errors and not to obtain significant results. To access the data, you can use the `params.test_data` dictionary defined in the `tests/config/test_data.config` file. If preprocessed files are needed, you can include an additional step in the workflow. For example, if we are implementing a module to index a BAM, but only have fastqs, we could first generate the BAM and then test if the index is generated.

In some cases, we will have a module with an optional input channel. If we do not want to include it, we can pass an empty list ([]) instead.

* `then` specifies the tests we will run. At a minimum, all tests should include the following checks:

- Checking that the process executed successfully:
```bash
assert process.success
```

- Checking that the files generated by the test remain consistent. 
```bash
assert snapshot(process.out).match()
```
The first time we run the [test](https://www.nf-test.com/docs/running-tests/), a `modules/tool/tests/main.nf.test.snap` file will be generated, containing information about the generated files. This file should also be uploaded to the repository to ensure stable execution.

> **IMPORTANT:** When running the test, files with Nextflow execution logs will be created in the `.nf-test` folder where the test is executed. Make sure the generated files are correct before uploading the code to the repository.

### File tests/modules/tests/tags.yml

This file contains links to other modules needed to run the tests. Only edit it if it is necessary to generate preliminary files before running the test.

### Finalizing the Module

Once all these steps are completed, we can make a PR with the new files. If the PR is accepted, the corresponding issue will be closed.
