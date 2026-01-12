# Problem Statement & Solution Document for "API Versioning, wihtout a Bridge version"

## Reality?

Currently, the API lacks a versioning schema. Deploying any breaking changes to the existing "legacy" endpoints would immediately disrupt service for all current users, leading to integration failures and loss of trust.

## Consequences?

Without a structured versioning path, we are trapped in a "frozen" state where we cannot improve the API without breaking the current user experience.

## Future?

Our API should evolve to support new business requirements and improved data structures while providing a seamless experience for existing integrators.

## Proposal!

We will implement an immediate versioning jump to move away from technical debt. This involves:

* Retaining the current unversioned endpoints in their "legacy" state to prevent breaking existing users.
* Directly introducing `/api/v1/` as the new standard, which will immediately incorporate the necessary breaking changes and optimized data structures.

```ruby
# config/routes.rb
Rails.application.routes.draw do
  
  # 1. Modern API (New standard with breaking changes)
  namespace :api do
    namespace :v1 do
      resources :users # New logic, optimized structures
    end
  end

  # 2. Legacy Support (The "Frozen" API)
  # These point to the original controllers before the refactor.
  # We add the legacy_flag to trigger deprecation warnings.
  scope defaults: { legacy_route: true } do
    resources :users, only: [:index, :show], controller: 'legacy_users'
  end
end

# app/controllers/legacy_users_controller.rb
class LegacyUsersController < ApplicationController
  before_action :add_deprecation_headers

  # This endpoint maintains the OLD data structure
  def index
    @users = User.all
    # Returning the old, unoptimized JSON format
    render json: @users.map { |u| { id: u.id, full_name: u.name } }
  end

  private

  def add_deprecation_headers
    response.headers['Deprecation'] = 'true'
    response.headers['Warning'] = '299 - "Legacy API. Please migrate to /api/v1/ for the modernized experience."'

    new_v1_url = "#{request.base_url}/api/v1#{request.path}"
    response.headers['Link'] = "<#{new_v1_url}>; rel='alternate'"
  end
end
```

