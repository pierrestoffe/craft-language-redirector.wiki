# Language matches

Languages matches are made between the array of languages you define in the `language-redirector.php` configuration file (referred to as _config languages_ here under) and the list of languages set in the visitor's browser preferences (referred to as _browser languages_ here under). The way the matches are made should feel quite natural but here are a few examples, just for clarity's sake.

## If nothing happens
If nothing happens after you installed the plugin from the Plugin Store, check if:
* the plugin is activated
* you defined the `languages` array in the configuration file
* the `languages` array keys are valid IETF language tags

Besides these frequent oversights the plugin also won't trigger any redirect if:
* no explicit nor implicit match can be made between the _config languages_ and the _browser languages_
* the Entry in the target language either doesn't exist or is disabled

## How matches are made
The examples below make the assumption that the `config languages` are defined as follows
```
'languages' => [
    'en' => 'english',
    'en-us' => 'american-english',
    'fr' => 'french',
],
```

With this in mind:
1. a redirection to the `english` Site will occur if any of these assumptions is true:
   * the _browser languages_ array only contains "en" or any "en" country-based code (eg. "en-ca") except for "en-us"
   * the _browser languages_ array contains "en" *and* any other language except for "fr" and "en-us"
   * the _browser languages_ array contains an "en" country-based code (eg. "en-ca") except for "en-us" *and* doesn't contain "fr"
   * the _browser languages_ array contains an "en" country-based code (eg. "en-ca") *and* at least one "fr" country-based code (eg. "fr-be") *and* the "en" country-based code has a lower index than any "fr" country-based code in the _browser languages_ array
   * the visitor's "lang" session key is set to "en" (this value would have been set when the plugin triggered a redirection earlier)
   * the "lang" URL query parameter is set to "en"

2. a redirection to the `american-english` Site will occur if any of these assumptions is true:
   * the _browser languages_ array only contains "en-us"
   * the _browser languages_ array contains "en-us" *and* any other language except for "en" and "fr"
   * the visitor's "lang" session key is set to "en-us" (this value would have been set when the plugin triggered a redirection earlier)
   * the "lang" URL query parameter is set to "en-us"

3. a redirection to the `french` Site will occur if any of these assumptions is true:
   * the _browser languages_ array only contains "fr" or any "fr" country-based code (eg. "fr-be)
   * the _browser languages_ array contains "fr" *and* any other language except for "en" and "en-us"
   * the _browser languages_ array contains a "fr" country-based code (eg. "fr-be") *and* doesn't contain "en" nor "en-us" nor any other "en" country-based code (eg. "en-ca")
   * the _browser languages_ array contains a "fr" country-based code (eg. "fr-be") *and* at least one "en" country-based code (eg. "en-ca") except for "en-us" *and* the "fr" country-based code has a lower index than any "en" country-based code in the _browser languages_ array
   * the visitor's "lang" session key is set to "fr" (this value would have been set when the plugin triggered a redirection earlier)
   * the "lang" URL query parameter is set to "fr"