1. Create a `<locale>.yml` in config/ - _for example en.yml for english, fr.yml for french_
2. Use en.yml as a reference to translate the variables
3. Include your locale in
  -  **available_locales** in the [the application_helper](https://github.com/andrew/24pullrequests/blob/master/app/helpers/application_helper.rb) 
  -  the [application configuration](https://github.com/andrew/24pullrequests/blob/master/config/application.rb#L39) 

**Bonus** Go through the existing locale files and [add your language](https://github.com/andrew/24pullrequests/blob/master/config/locales/en.yml#L87). [Google translate](http://translate.google.com/) should be able to help you with that.

If you then run the application, you should see your language in the dropdown!