While working on feature specs, you can follow what is happening live in Capybara's driver.

Steps:
1. Launch our Docker Compose setup for Capybara
```
docker-compose -f docker-compose.yml -f docker-compose.selenium.yml run --service-ports --use-aliases --rm frontend bash -l
```
2. Connect to Capybara's driver with your VNC client at `localhost`
3. *Optional*: Set a breakpoint in your feature specs with Pry: `binding.pry`
4. Run some feature specs, for example: `bundle exec rspec spec/features/something_spec.rb`
5. *Optional*: Debug with the usual Pry (+ byebug) commands, such as: `next`, `continue`, etc...