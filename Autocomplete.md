if there is need for autocomplete in a form field. Please use the standard solution provided by OBS.

Check the [autocomplete.js](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/assets/javascripts/webui/autocomplete.js) and [excluded_requests#index](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/views/webui/staging/excluded_requests/index.html.haml).

We use the jQuery [autocomplete](https://jqueryui.com/autocomplete/) plugin and we have a generic partial to handle it [here](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/views/webui/shared/_autocomplete.html.haml)

Basically:

- Create an autocomplete method in the controller, responding with the query in json. The param name is `term`. 

**Important:** The returned data should be an array of strings.

- Add the `shared/_autocomplete` view to your form. It basically set all the necessary information in the autocomplete field. 

**Important:** Pass the `data: { source: ... }` pointing to your new autocomplete method