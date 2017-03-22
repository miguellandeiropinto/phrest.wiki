# PhRest CLI

PhRest CLI is a PHP command-line tool to help the management of your project/app.

You can find the the script in the **_/bin_** directory. In order to execute a command you need to open the cmd/terminal in the _/bin_ directory.

All commands start with **_phrest_**.

There are several commands:
* `phrest init` - Creates the _app.yml_ file that stores your app config;
* `phrest install` - Updates the _.htaccess_ file and sets envoirment variables;
* `phrest <entity> <name> [<values...>]` - Creates an entity (controller/model) with the <name> specified and the [<values>..]);
* `phrest config <name>` - Displays the value of a configuration item (Ex: db:host = localhost);
* `phrest config set <name> <value>` - Sets the value of a configuration item (Ex: db:port 3306) (Execute `phrest install` after to apply changes);
* `phrest config setEnv <name> <value>` - Sets a envoirment variable (Execute `phrest install` after to apply changes);
* `phrest config deleteEnv <name>` - Removes a envoirment variable (Execute `phrest install` after to apply changes);