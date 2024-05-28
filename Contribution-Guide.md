# How to participate? 

First, you need to join our [Slack](https://join.slack.com/t/bioinfo2021wp2/shared_invite/zt-r3pt4pgg-dDiXcO4ZiJbFbIls73uBVg) channels and contact the WP coordinators:
- Carlos Ruiz ([cruizarenas@unav.es](mailto:cruizarenas@unav.es))
- Pablo Mínguez ([pablo.minguez@quironsalud.es](mailto:pablo.minguez@quironsalud.es))
- Daniel López ([daniel.lopez.lopez@juntadeandalucia.es](mailto:daniel.lopez.lopez@juntadeandalucia.es))

To collaborate, you will need to request an invitation to be able to upload changes to the repository.

The workflow involves completing various tasks listed in the [issues](../issues) section. The issues are classified into three main categories, ordered from least to most difficult:

1. **Modules**: Modules introduce new software or commands into the Nextflow environment. They define a specific task to be executed in Nextflow.
2. **Subworkflows**: Subworkflows are a set of modules that perform a specific task.
3. **Pipeline Modifications**: These tasks involve adding functionalities to the pipeline, such as a new subworkflow or different data flow options, or modifying general aspects of the pipeline like configuration.

Once you have decided on the issue you want to work on, you must [assign yourself](https://docs.github.com/en/issues/tracking-your-work-with-issues/managing-issues/assigning-issues-and-pull-requests-to-other-github-users#assigning-an-individual-issue-or-pull-request) to the issue. Assigning issues helps other collaborators know what issues are being worked on and prevents duplication of work.

Next, you can start working on resolving the issue. More information on how to implement [[modules|New-modules]] can be found in the wiki. Implementing subworkflows is very similar, using the nf-core tools related to subworkflows.

To maintain repository stability, contributions should be made by creating branches and making pull requests to the `devel` branch. More information about the process can be found [[here|How-to-contribute]].

Finally, we have defined guidelines for the structure of the code to be implemented in this repository. It is highly recommended to read these [[guidelines|Pipeline-Implementation-Guidelines]] before starting to code.

# Where to Start?

We have prepared a brief introduction to Nextflow to help you get started. In the [repository](https://github.com/yocra3/nextflow_introduction/), you will find a PowerPoint presentation and several example scripts in Nextflow. These scripts can be executed and will help deepen your learning. The presentation includes various links to other resources for continued learning.

If you are already familiar with Nextflow, the next step is to start implementing a [[module|New-modules]]. Modules mainly involve defining a process and implementing tests. Implementing the tests involves defining channels and executing processes. Therefore, you will learn to work with the two main parts of Nextflow in a simple scenario.

Finally, you can proceed to define subworkflows. Subworkflows involve different processes and usually require handling and transforming channels, which are more complex tasks.
