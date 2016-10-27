# Plugin Structure

Plugins should be added to the plugins directory of Serpico. At a minimum they require a plugin.json file which has the following:
```
{
  "name": "TestPlugin",
  "description": "Test Plugin is a test.",
  "link":"/TestPlugin/hello",
  "enabled": false,
  "report_view": false,
  "admin_view": false
}
```

The values above are:

> _Name_: Name of the plugin, cannot contain spaces.

> _Description_: Describes the function of the plugin.

> _link_: The main page of the plugin, linked from the plugin list page.

> _enabled_: If the plugin is enabled or not.

> _report_view_: Should the plugin be accessible in reports.

> _admin_view_: Should the plugin be accessible from the administration menu.

