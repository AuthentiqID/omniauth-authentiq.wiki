If you are familiar with OmniAuth gems, all you need to do is install and declare Authentiq in the omniauth.rb initializer.

## Installation

Add this line to your application's Gemfile

```ruby
gem 'omniauth-authentiq'
```

Then bundle:

    $ bundle install

# Basic Usage with Rails

```ruby
use OmniAuth::Builder do
  provider :authentiq, ENV['AUTHENTIQ_KEY'], ENV['AUTHENTIQ_SECRET'],
           scope: 'aq:name email~rs aq:push',
           enable_remote_sign_out: false
end
```

This should get you up and running quickly.

However if you want more information, you can continue reading to the [next chapter](https://github.com/AuthentiqID/omniauth-authentiq/wiki/Scopes,-redirect-URI-configuration-and-responses) about available scopes, redirect URI configuration and response examples.