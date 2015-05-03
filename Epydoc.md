# Introduction #

An Eclipse external configuration was added as a file named 'Epydoc.launch' in the project to start the generation of Epydoc documentation for Eclipse projects.
# Details #

The configuration works on convention. Here are the criteria to make it work:

  * Create a file named 'epydoc.conf' in the project for which you want documentation to be generated (this file is used for the Epydoc option --config);
  * Create a file link to the Epydoc tool in the neo-web2py-project named 'epydoc' (this how the configuration can reference the tool).

This the convention used for all neo and uc projects so the tool will work without configuration on them.

To generate the documentation for a project. Select the Eclipse project (in the Navigator view for example) and then choose Run > External Tools > Epydoc.