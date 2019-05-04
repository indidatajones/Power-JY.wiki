# [Binder Documentation](https://mybinder.readthedocs.io/en/latest/)

Binder allows you to create custom computing environments that can be shared and used by many remote users. It is powered by BinderHub, which is an open-source tool that deploys the Binder service in the cloud. One-such deployment lives here, at mybinder.org, and is free to use. For more information about the mybinder.org deployment and the team that runs it, see About mybinder.org.

This documentation provides information for those who wish to use a pre-existing BinderHub deployment such as mybinder.org. If you’d like documentation on how to create and administer your own BinderHub deployment, see the BinderHub documentation, which guides you through deploying your own BinderHub.

Getting Started with Binder
If you’re just getting started with Binder, see the pages below…

Getting started with Binder

Getting started with Binder
What is the Binder Project?
What is a Binder?
Preparing a repository for Binder
A Binder example
Common usage patterns in Binder
Choose from many open source languages
Choose from multiple user interfaces
Creating live demonstrations
Share computational work or papers
Sharing course content and educational material
Generating interactive open-source package documentation
How-To guides and Tutorials
The following sections discuss some more in-depth topics on preparing and sharing your Binder repository. How-To guides are shorter, actionable patterns that accomplish something specific. Tutorials are more high-level and thorough, and often cover more conceptual topics.

Note
Binder is a research pilot, whose main goal is to understand usage patterns and workloads for future evolution and development. It is not a service that can be relied on for critical operations.
How to...

Choose languages for your environment
Configure the user interface
Generate custom launch badges for your Binder repository
Track repository data on mybinder.org
Share JupyterLab Workspaces with a repository
Tutorials and in-depth guides

Ensure reproducibility for your Binder repository
Pin dependencies
Using Dockerfiles
Use a Dockerfile for your Binder repository
When should you use a Dockerfile?
Preparing your Dockerfile
Ensuring reproducibility with Dockerfiles
Sample repositories and configuration
The following is a list of sample repositories showing off various things you can do with Binder configuration files.

Sample repositories and configuration

Sample Binder Repositories
Managing languages
User interfaces
System environents
Data and reproducibility
Dockerfile environments
Configuration Files
environment.yml - Install a Python environment
requirements.txt - Install a Python environment
setup.py - Install Python packages
Project.toml - Install a Julia environment
REQUIRE - Install a Julia environment (legacy)
install.R - Install an R/RStudio environment
apt.txt - Install packages with apt-get
DESCRIPTION - Install an R package
manifest.xml - Install Stencila
postBuild - Run code after installing the environment
start - Run code before the user sessions starts
runtime.txt - Specifying runtimes
default.nix - the nix package manager
Dockerfile - Advanced environments
Finally, here is a list of interesting Binder repositories from around the web:

Interesting Binder repositories from around the web
Textbooks and teaching
Open source software
Scientific research and reproducibility
See the Binder Examples GitHub organization for more Binder repositories demonstrating its functionality.

The Binder Community
These pages cover more advanced topics in the Binder ecosystem, community guidelines for users and developers, and information about the mybinder.org service.

Binder community

mybinder.org Usage Guidelines
Frequently Asked Questions
Status of mybinder.org
About mybinder.org
mybinder.org status and reliability
More information about Binder
Citing Binder
If you publish work that uses Binder, please consider citing the Binder paper from the 2018 SciPy proceedings!

Here is a citation that you can use:

Jupyter et al., "Binder 2.0 - Reproducible, Interactive, Sharable
Environments for Science at Scale." Proceedings of the 17th Python
in Science Conference. 2018. 10.25080/Majora-4af1f417-011
Copy to clipboard
Getting started with Binder

## [Common usage patterns in Binder](https://mybinder.readthedocs.io/en/latest/using.html)

This page describes some common patterns and use-cases for Binder. If you’re new to Binder, we recommend checking out Getting started with Binder for an introduction to Binder, repository structure, and how to build your own repository.

For a more complete list of sample repositories for use with Binder, see the Sample Binder Repositories page.

Choose from many open source languages
Binder runs on JupyterHub, a language-agnostic tool for serving data analytics sessions in the cloud. This means that you can build Binders using many popular open source languages.

For example, here’s a short list of Binder repositories that are built with several popular languages:

Python
A simple pip environment.
An Anaconda Python environment.
R
Using R, RStudio, and Shiny.
Julia
A simple Julia repository.
You can also control the versions used for each of these languages. For more information about this, see the Configuration Files page.

Choose from multiple user interfaces
BinderHub is also agnostic to the specific user interface that you’d like to share with your Binder repository. BinderHub will make some assumptions about the interface you’d like depending on the environment you specify (for example, if you use Python and have Jupyter Notebooks in the repository, Binder will use a notebook interface for links). However, you can configure Binder to use whatever interface you’d like.

For example, here are a few repositories demonstrating different user interfaces.

The Classic Notebook interface
Jupyter Lab
The nteract interface
RStudio sessions
For a more complete description of the interfaces people have used with Binder, see Configure the user interface.

Creating live demonstrations
Binder is useful if you want to interactively demonstrate something to a group of people, and would like them to immediately interact with the material as well.

There are several tools that make it easy to show off computational ideas and narratives. For example, you can build a Binder that is powered by Jupyter Notebooks, or turn them into an interactive presentation with RISE.

If you’re using Binder for a presentation, demo, or tutorial, just make sure that you’ve built the latest version of your Binder repository before you share a link with your audience to ensure that the build process has completed.

Share computational work or papers
Another common use for Binder is to use Binder to quickly show off your data science work. For example, if you’d like to share some analyses and visualizations on a dataset of interest. In this case, it is common to “prepare” your Binder repository for the analysis. For example, by downloading and modifying some data.

Binder allows you to run an arbitrary script after the environment has been installed. This is accomplished with a ``postBuild`` file. It will be run from the shell.

The Docker image for the repository will be run after the postBuild script has finished, meaning that the state of the repository will be baked into the image itself. Be careful - this means that if you download a 10GB dataset, you’ll have at least a 10GB Docker image for your repository.

Another common task is to ensure some code is run just before users begin their session. You can accomplish this with a ``start`` configuration file. This file will be run just before an interactive session begins. It will not be baked into your Binder repository’s Docker image.

Sharing course content and educational material
Binder gives users quick, interactive experiences with computational material that you provide. This can be useful in a teaching context, where you’d like students to quickly dive-in to the work you are covering.

It is beyond the scope of the Binder documentation to cover the many ways that Binder can be used in an educational context. We recommend checking out the Jupyter for Education guide for a collection of information about creating courses with open source content, including how to incorporate Binder into your course.

Generating interactive open-source package documentation
Binder is a useful resource for those who are developing packages in an open source language such as Python, Julia, or R. It’s important to give users the ability to quickly interact with features, APIs, and tutorials that teach people how (and why) to use a package.

Binder is useful for generating quick, interactive experiences that serve this purpose. For example, Sphinx-Gallery allows you to build documentation from Python examples and create a visual gallery for each. It can automatically create Binder links for each page. In addition, the R community has a tool called holepunch that helps you quickly generate binder-ready repositories for R workflows.

For more information about all of the things you can do with Binder, see the Configuration Files page or see the whole Binder Documentation.

Getting started with BinderChoose languages for your environment
Table of Contents
Getting started with Binder

Getting started with Binder
Common usage patterns in Binder
Choose from many open source languages
Choose from multiple user interfaces
Creating live demonstrations
Share computational work or papers
Sharing course content and educational material
Generating interactive open-source package documentation
How to...

Choose languages for your environment
Configure the user interface
Generate custom launch badges for your Binder repository
Track repository data on mybinder.org
Share JupyterLab Workspaces with a repository
Tutorials and in-depth guides

Ensure reproducibility for your Binder repository
Use a Dockerfile for your Binder repository
Sample repositories and configuration

Sample Binder Repositories
Configuration Files
Interesting Binder repositories from around the web
Binder community

mybinder.org Usage Guidelines
Frequently Asked Questions
Status of mybinder.org
About mybinder.org
mybinder.org status and reliability
More information about Binder