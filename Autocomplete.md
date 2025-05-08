If there is need for autocomplete in a form field, please use the standard solution provided by OBS.

We use the jQuery [autocomplete](https://jqueryui.com/autocomplete/) plugin implemented in [autocomplete.js](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/assets/javascripts/webui/autocomplete.js), and we have a generic partial to make use of it [here](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/views/webui/shared/_search_box.html.haml)

All you have to do is to:

- Create an autocomplete method in the controller (or use an existing one if any), responding with the query in json. The param name is `term`. **Important:** The returned data should be an array of strings.
- Use the `shared/_search_box` partial (see a minimal example [here](https://github.com/openSUSE/open-build-service/blob/83b220c99b3876f6619a65ba589a757d7857df54/src/api/app/views/webui/groups/_add_group_user_modal.html.haml#L9-L10)). **Important:** Pass the `data: { source: <your_autocomplete_path> }` parameter.