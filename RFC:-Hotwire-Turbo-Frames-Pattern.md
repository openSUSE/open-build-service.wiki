[What is this?](https://github.com/openSUSE/open-build-service/wiki/How-to-Introduce-Software-Design-Patterns)

Approved by:

## Reality?
As developers, in OBS we need to insert partials into views while they are already loaded. Sometimes this is used for the purpose of delaying rendering and sometimes it's used as a reaction to a users' action. For this purpose, we frequently use AJAX with supporting JS. This affects views, controllers and javascript.

For example:
* https://github.com/openSUSE/open-build-service/blob/master/src/api/app/assets/javascripts/webui/comment.js
* https://github.com/openSUSE/open-build-service/blob/master/src/api/app/views/webui/package/update.js.haml

## Consequences?
It gets cumbersome, both in terms of maintaining a big library of code that essentially does the same thing, and in terms of writing new code. There is no one way to do it, and so the implementations that are there are generally messy and filled with various patches on top of the old code for the new things to work.

## Future?
There needs to be one way to go about writing this kind of code. The simpler the better. If possible, we would be using a minimal amount of javascript that reacts to a button with an appropriate tag being pressed or a page element with appropriate page being made visible.

## Proposal! 
Replace all of this functionality with [Turbo Frames](https://turbo.hotwired.dev/reference/frames). Turbo Frames allow us to render partials for pages using `turbo-frame` tag. It mimics functionality of the old html frame tags, by allowing you to navigate within the frame, including submitting forms and displaying the modified contents of the data after submission. It also allows you to break out of the frame to perform a full page navigation if required.

Turbo documentation has a more in depth breakdown of the features of Frames, you should follow the guidance of the [Turbo Frames Reference](https://turbo.hotwired.dev/reference/frames) for documentation on how to use them, as well as check out [Turbo Frames Handbook](https://turbo.hotwired.dev/handbook/frames) for more guidance about the individual features.