If you want to change the Plutus views' layout. You can do one of the followings.

1. Set Plutus layout in `application.rb`
2. Override Plutus controller and set layout there

## Set Plutus layout in `application.rb`

```ruby
config.to_prepare do
  Plutus::ApplicationController.layout 'application'
end
```

## Override Plutus controller and set layout there

- create `application_controller.rb` under `plutus` folder under `controllers` folder with the following content

```ruby
module Plutus
  class ApplicationController < ::ApplicationController
    layout 'application'

  end
end
```

- this approach is better if you also want to do other staff like authentication and authorization for the Plutus
- make sure the layout has the links prefix with `main_app` or `plutus`. Read more detail in [Rails guide](https://guides.rubyonrails.org/engines.html#routes)