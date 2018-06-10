If nothing happens after you installed the plugin from the Plugin Store, check if:
* the plugin is activated
* you defined the languages array in the configuration file
* the languages array keys are valid IETF language tags

Besides these frequent oversights the plugin also won't trigger any redirect if:
* no explicit nor implicit match can be made between the config languages and the browser languages
* the Entry in the target language either doesn't exist or is disabled

I would suggest to use Firefox when testing the plugin, as they make it very easy to update language preferences.