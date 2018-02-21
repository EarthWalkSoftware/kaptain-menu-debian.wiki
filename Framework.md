### Framework Overview
Overview of the kaptain-menu-debian framework.
____
The framework script is a wrapper around the actual menu template, or grammar, script.  The template provides a standard view of the options and commands available in the menu.  

The framework structure provides 
- initialization of defined environment variables to provide initial settings for the template;
- creation of a start-up script by passing the modified template to the Kaptain interpreter for presentation and modification; and
- logic to save the results of the create/edit.

