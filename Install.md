# Install

1. Clone PhRest to your development envoirment;
2. Open command-line prompt in the "_bin_" directory;
3. Run "**phrest init**", this will create the app.yml file on the root of your project with the default configuration;
4. Edit the _app.yml_ file, or use phrest script to change the configuration - Example: **phrest config set db:user root**;
5. You can run "**phrest config setEnv [name] [value]**" to define a envoriment variable in the _.htaccess_ file;
6. You can also use "**config deleteEnv [name]" and "config getEnv [name]**" to manage envoirment variables;
7. run "**phrest install**" to apply the changes made;