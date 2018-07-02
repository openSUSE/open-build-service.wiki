# Linters

## Rubocop

We have two Rubocop setups, one for the rails application (located in `src/api/`)
and one for all the other ruby code (located in the root directory of the repository).
Each setup has two rake tasks, one for generating the Rubocop todo configuration
and one for running Rubocop with this configuration.

All the Rubocop configuration that affects both, the rails code and the other ruby code,
goes into `.rubocop.yml`. All configuration that only affects rails, like rails cops,
goes into `src/api/.rubocop.yml`.

### Rubocop tasks

#### Running Rubocop

This runs Rubocop with the current configuration.

```bash
rake dev:lint:rubocop # Run both Rubocop tasks
rake dev:lint:rubocop:rails
rake dev:lint:rubocop:root
```

#### Updating the Rubocop configuration

This updates the `.rubocop_todo.yml` file.

```bash
rake dev:lint:rubocop:auto_gen_config # Update both configurations
rake dev:lint:rubocop:auto_gen_config:rails
rake dev:lint:rubocop:auto_gen_config:root
```

#### Autocorrecting offenses

```bash
rake dev:lint:rubocop:auto_correct # Autocorrects offenses for both configurations
```