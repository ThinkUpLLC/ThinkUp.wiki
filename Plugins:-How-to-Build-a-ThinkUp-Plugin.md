Check the Twitter and Facebook plugins for examples of the state of the art of a ThinkUp plugin.

A plugin is located in <code>/path/to/thinkup/webapp/plugin/pluginname/</code>. Some notes on directories within a plugin directory:

* <code>assets</code>: Like the main webapp, assets is where you store images, CSS, and JS for your plugin.
* <code>controller</code>: This directory contains the guts of your plugin, and all PHP files in this directory get auto-included in ThinkUp at runtime. Here you define the functions that run your plugin, and register them with the <code>Crawler</code> and <code>Webapp</code> objects.
* <code>tests</code>: All your plugin's model and controller methods should have regression tests. Include the tests in this directory, and any test data in the <code>testdata</code> directory.
* <code>view</code>: Your plugin's Smarty templates live here.
* Any other files in your plugin's directory will be available as regular web pages, like authorization callback URLs.
