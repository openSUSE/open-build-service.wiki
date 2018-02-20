# Code Style

## Ruby code Style

We are using [Rubocop](https://github.com/bbatsov/rubocop) to check the code style. We are following the [Rubocop defaults](https://github.com/bbatsov/rubocop/tree/master/config), except the exceptions in [.rubocop.yml](https://github.com/openSUSE/open-build-service/blob/master/.rubocop.yml). We are **not** following any other style conventions, such as the [SUSE style guide](https://github.com/SUSE/style-guides).

The decision of adding a new style rule (Rubocop project) is made when updating Rubocop. In the PR for updating it, you can raise you concerns if you don't agree with the default Rubocop configuration. The developers team should reach an agreement about all the new style rules. If an agreement is not possible, the rule will get disabled in [.rubocop.yml](https://github.com/openSUSE/open-build-service/blob/master/.rubocop.yml).

If you don't agree with already agreed style rule, please open an issue to reach a new agreement with the development team. Do not send a PR to change style rules that haven't been accepted.

Note that the offenses in [.rubocop_todo.yml](https://github.com/openSUSE/open-build-service/blob/master/.rubocop_todo.yml), are rules we have already agreed on but that we didn't solve yet (most likely because we didn't have time). That means that those offenses can be solved without a previous discussion. In case that you don't agree with an already introduced style rule, you can open a PR to discuss about it, but do not complain when solving the offenses.