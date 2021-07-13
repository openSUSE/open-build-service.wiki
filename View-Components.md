## Using View Components... or How to Build Reusable, Testable and Encapsulated View Components in Ruby on Rails

- Components are located under [src/api/app/components](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/components)
- Component previews are located under [src/api/app/spec/components/previews](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/spec/components/previews)
- To use [helpers](https://github.com/openSUSE/open-build-service/tree/master/src/api/app/helpers) in components, use the `helpers` proxy. So if you have a helper method named `user_icon`, use it inside a component with `helpers.user_icon`.
- Explain `policy_user` methods from `ApplicationComponent`
