Mounted Plutus itself is open to public.

This can be protected by overriding the `Plutus::ApplicationController` and add security measures.

In the following example, Devise and Pundit is used for authentication and authorization.

```ruby
# in app/controllers/plutus/application_controller.rb
module Plutus
  class ApplicationController < ::ApplicationController
    before_action :authenticate_user!
    before_action :check_permission

    protected

    def check_permission
      authorize(:plutus, :accessible?)
    end
  end
end
```

```ruby
# in app/polocoes/plutus_policy.rb
class PlutusPolicy < ApplicationPolicy
  def accessible?
    user.owner?
  end
end
```
