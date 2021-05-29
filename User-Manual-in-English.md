# Getting started with Scaffold

Scaffold - a cross-platform program, equipped with a concise console interface, for quick and easy creation and initial configuration of projects in a variety of programming languages (C#, Go, etc.), a large number of types of the final program (console, webapi, etc.), as well as the ability to connect useful plug-ins (docker, kubernetes, etc.). 

To learn more about Scaffold, click on one of the items:

- [Getting started with Scaffold](#getting-started-with-scaffold)
  - [Reference for usage (Help)](#reference-for-usage-help)
    - [Русский](#русская-ссылка)
  - [Displaying the list of available templates](#displaying-the-list-of-available-templates)
  - [Create command](#create-command)
    - [The very first template](#the-very-first-template)
    - [Adding standard open project files (Readme, Licence, Contributing, Code of product)](#adding-standard-open-project-files-readme-licence-contributing-code-of-product)
    - [Adding Git files](#adding-git-files)
    - [Using other plugins (docker, kubernetes)](#using-other-plugins-docker-kubernetes)
  - [Adding your own templates](#adding-your-own-templates)

## Reference for usage (Help)

### Русская ссылка

To get detailed information on the use and available options of the command, you can use the Help command (-h, -?, --help).

(For the demonstration here in the farthest, use the Windows PowerShell console window)

Display the reference information for the root command.

![Demonstration of the -h option. Basic](https://i.imgur.com/JSD0IEK.png)

Output the help information for the **create** command.

![Demonstration of the -h option. The create command](https://i.imgur.com/F74ByTn.png)

## Displaying the list of available templates

You can use the List command (-l, --list) to display a complete list of available templates.

Display a list of available templates.

![Demonstration of the -l option](https://i.imgur.com/IHev2I1.png)

## Create command

### The very first template

To generate the first project with Scaffold, the console prompts you to specify a number of args, options and flags.

The mandatory arguments that must be specified when generating a project include:

- *language* - The language of the template to be generated. It depends on the template
- *template-name* - The template used to create the project when executing the command

The basic options include:

- -n, --name \<name\> - Sets the name of the project
- -o, --output\<output\> - Sets the location where the template will be used
- -v, --version\<version\> (REQUIRED) - Sets the version of the SDK
                                
Other options can be found in [help](#reference-for-usage-help).

An example of creating an application project in C#, using the console template, named MyExample, on the path `C:\MyProjects\` and with SDK version net5.

![Demonstration of the create command](https://i.imgur.com/vbOcTmZ.png)

### Adding standard open project files (Readme, Licence, Contributing, Code of product)

Many Open Source projects also require you to write/copy the Readme, Licence, Contributing, Code of product files when creating them. With Scaffold you can easily solve this problem with a few flags.

List of options:

- -rm, --readme - Adds README.md file
- -li, -license - Adds a LICENSE file
- -con, -contributing - Adds the CONTRIBUTING.md file
- -cop, --codeofproduct - Adds the file CODE_OF_PRODUCT.md

Example of creating project from previous [item](#the-very-first-template) with addition of Readme, Licence, Contributing and Code of product files.

![Demonstration of the -rm -li -con -cop flags](https://i.imgur.com/cUpjKiU.png)

### Adding Git files

Since version control systems are often used when creating a project, Scaffold provides the ability to add support for Git, as well as .gitinore, GitHub Workflows, and GitLab CI files to the project using the appropriate flags.

List of options:

- --git - Adds support for Git
- -gi, --gitignore - Adds a .gitignore file
- -ghw, -githubworkflows - Adds files for GitHub Workflows
- -glci, -gitlabci - Adds files for GitLab CI

Example project creation of one of the previous [items](#the-very-first-template) with the addition of Git support and .gitinore, GitHub Workflows and GitLab CI files.

![Demonstration of how the --git -gi -ghw -glci flags work](https://i.imgur.com/CIQThWR.png)

### Using other plugins (docker, kubernetes)

Using syscons to deploy applications in containers has become more and more popular lately, so the Docker development team has also taken care to quickly integrate docker and kubernetes into the project with the appropriate flags.

List of options:

- --docker - Adds support for Dockerfile
- -di, --dockerignore - Adds a .dockerignore file
- -kn, -kubernetes - Adds Kubernetes support

Example of creating a project of one of the previous [items](#the-very-first-template) with docker and kubernetes support and a .dockerignore file added.

![Demo of the --docker -di -kn flags](https://i.imgur.com/7BeXt9q.png)

## Adding your own templates

Sometimes you may not have the templates you need. But that's okay, Scaffold provides for that as well. Here is a short guide on how to create your templates and add them to the general list of all templates.
(All actions take place on Windows 10 x64)

Description of the template structure:

1. First, let's find the templates folder, which is next to the Scaffold executable
![Templates folder](https://i.imgur.com/HcS2A6A.png)
2. Inside `templates` you can see a list of the template folders for the different languages
![Folders languages](https://i.imgur.com/Li4SaRO.png)
3. Inside the `c#` folder you can see a list of folders of specific templates
![Templates-name folders](https://i.imgur.com/QXhz56k.png)
4. Inside the `console` folder you can see the tagged folder `{{.ProjectName }}` and the file `template.yml
![Folders console](https://i.imgur.com/zkWi4s5.png)
5. The `template.yml` file describes the configuration of plugins such as docker and kubernetesm.
6. Inside the `{{ .ProjectName }}` folder are files and folders marked with special tags. The following tags are currently available:
   - `{{ .ProjectName }}` - Project Name
   - `{{ .Version }}` - Version of the project
   - `{{ .Description }}` - Project Description
![Folders {{ .ProjectName }}}(https://i.imgur.com/zkWi4s5.png)

To add a template, simply add a folder with the template, consistent with the above structure.