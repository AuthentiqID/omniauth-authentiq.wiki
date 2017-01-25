## Issuer paramater for Backchannel Logout
When working on an promise installation of Authentiq (e.g. for a local authentication service), an additional parameter for `issuer` will need to be declared in the [Omniauth initializer](https://github.com/omniauth/omniauth/wiki).

For example

``` ruby
config.omniauth :authentiq, ENV["AUTHENTIQ_APP_ID"], ENV["AUTHENTIQ_APP_SECRET"], 
                {
                scope: 'aq:name email~rs address phone aq:push',
                enable_remote_sign_out: (
                    lambda do |request|
                      if Rails.cache.read("application_name:#{:authentiq}:#{request.params['sid']}").present?
                        Rails.cache.delete("application_name:#{:authentiq}:#{request.params['sid']}")
                        true
                      else
                        false
                      end
                    end
                  )
                },
                issuer: 'https://connect.onpremisedomain.com/'
```

