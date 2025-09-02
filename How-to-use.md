
If you want to launch the server from your command line, type `cargo run -- --use-tcp`. By adding the use-tcp argument, the server is available outside of an extension context (by default server is launched by vscode with stdio as input-ouput) 

### Launch in debug mode

If you don't want to build the package but rather launch it in your vscode instance and use your debugger, follow the next steps. The project is designed to work in multi-root workspace.

- To open the project, open a multi-root workspace and create 2 roots: the vscode directory and the server directory. This way you will have the server and the vscode extension opened and debuggable.
- Go in the debug menu (ctrl-shif-D) and launch the wanted configuration:
 - Launch VsCode client: launch only vscode with the extension, but without the server. Useful for working on UI.
 - Launch Server: Launch only the server and make it wait for message on its local port.
 - server + client: Launch both of them, but as separated projects. It will be the same than launch the final vsix, except that the server is not launched by the client but by your debugging session. It means that any restart wanted by the client will crash (in case of configuration update). So if you want to select another configuration in debug mode, change your configuration and restart the project.

The other debug configuration are the tests. To run tests, you should start first by the "Test Setup" to ensure that your test setup is well configured, then you can launch any test you want.
To setup test, you actually have to change the path to your odoo community at this [line](https://github.com/odoo/odoo-ls/blob/master/server/tests/unit/setup.py#L27)

# Installation

The language server requires an extension that will provide it in your IDE. Follow the guide matching to your IDE:

## VsCode and VsCodium

The best way to install it is via the marketplace. Open your vscode, and go on the left bar. Click on `Extensions`. Search for the extension `Odoo` and take the one published by Odoo. You can choose between the release and the pre-release version. The second one can be unstable, but will provide more features than the first one.

### Note on manual installation

You can install your installation manually if you downloaded it from the marketplace or build it yourself.
As for the marketplace solution, go in your `extensions` tab, and click on the three dots on the top of the extensions window, then choose `install from vsix`. Choose your vsix file you want to install. That's it !

# Setup your extension

## VsCode

The extension work by loading a specific Odoo version, then analyze your code with it.
To create, change or delete your configurations, select the Odoo button

![help_1](https://github.com/odoo/odoo-ls/assets/31888904/2c02cdb5-31aa-42b2-a409-52828792f9f7)

On the dropdown that will be displayed, you can choose the configuration you want to use on the actual workspace

![help_2](https://github.com/odoo/odoo-ls/assets/31888904/792a491b-377e-439c-a2f5-52eb362de2ac)

You can edit an existing configuration by clicking on the wheel

![help_3](https://github.com/odoo/odoo-ls/assets/31888904/1d725ba1-0069-46f8-887b-a7740a02cfa6)

If you edit or create a configuration, you should see this page

![help_4](https://github.com/odoo/odoo-ls/assets/31888904/9506bbf1-71fd-4008-bde3-e20f94585220)

that will allow you to specify the details about your configuration. Choose a name, give your path to Odoo community and to your python executable.

Notes:
- You can choose a python that is in a virtual environment, it will be used in it.
- You can add all your addons path in the last box. Put the same directories you put in your command line.

# Use it

To use the extension, write your code ! The different features will activate by themselves when needed. See [Features](https://github.com/odoo/odoo-ls/wiki/Features)