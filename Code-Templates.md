# Code Templates

_This is conceptual and development has not begun_

Code templates are the files that are used to scaffold an application with working code.  
The difference between templates and snippets is that templates create working code and 
require minimal code if any whereas snippets are code shells and provide no functionality.

## Usage

To add templates to the system, you can add templates easily.  You can query the 
template database with

```bash
jenny template --search [templateName]
```

To install a template, execute:

```bash
npm @templates/[templateName] --saveDev
```

This will not only download the template, but add the developer dependency, so when another user
initially loads the project as templates will be loaded with modules.

## Template Packages

Although templates can be packaged and always downloaded as a single file, developers may find
 it more beneficial to group templates into a package.  For example, a package could be called 
Angular.NET and there could be templates for the entire stack, from Entity Framework to client side 
Javascript.  This concept would allow someone to download a front-end package, like Angular, a 
data access layer package, like Entity Framework and then a Rest Api package.

Determining how to make this seamless is the difficult concept.  This can be achieved by giving 
each package the ability to change just a bit.  For example, Angular might use a Rest API or a Xml 
based API - these differences are passed as parameters during creation.  Additionally the package 
could be specifically labeled and created for a certain technology hook.