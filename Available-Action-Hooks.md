 * `inpsyde_mlp_init`
This hook is called upon instantiation of the main class

 * `mlp_blogs_add_fields`
Allows modules to add form fields to the Multilingual Press blog settings screen

 * `mlp_blogs_add_fields_secondary`
Same as above, with lower priority

 * `mlp_blogs_save_fields`
Modules can hook in here to handle user data returned by their form fields

 * `mlp_options_page_add_metabox`
This hook registers a metabox on the Multilingual Press options page. Use `Inpsyde_Multilingualpress_Settingspage::$class_object->options_page` for 'screen' parameter.

 * `mlp_settings_save_fields`
Handles the data of the options page form. Function parameter contains the form data

 * `mlp_modules_add_fields`
Add data to the module manager. Probably obsolete in the future.

 * `mlp_modules_save_fields`
Hooks into the module manager's saving routine.

***
### More documentation

* [Home of Documentation Wiki](https://github.com/inpsyde/multilingual-press/wiki)
* [Public-Functions](https://github.com/inpsyde/multilingual-press/wiki/Public-Functions)
* [Available Action Hooks](https://github.com/inpsyde/multilingual-press/wiki/Available-Action-Hooks)
* [Available Filter Hooks](https://github.com/inpsyde/multilingual-press/wiki/Available-Filter-Hooks)