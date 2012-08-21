If you provide enough info about your API, you can generate simple CLI client. It is rather skeleton but sufficient for simple use. There is rake task for it: <tt>rake apipie:client</tt>. If you need just ruby bindings (to include them as gem in another application), run `rake apipie:client:bindings`. 

Both tasks have one optional argument `suffix`, you can use it to specify fully customized name, default suffix is "_client". Generated client name consist of "app name from config"+"suffix".

This task create directory named *app_name_suffix* with client files.
It uses [REST Client](https://github.com/archiloque/rest-client) for HTTP communication and [Thor](https://github.com/wycats/thor) for easy interaction from cli.

## Example usage:

    ./bin/client                 # list of all available resources
    ./bin/client user            # list of methods with description
    ./bin/client user help show  # show method description and parameters
    ./bin/client help user:show
    ./bin/client user show --id=5 --screen-name=pajk  # get /users/5?screen_name=pajk and print response body
    ./bin/client user create --user=username:foo password:bar.

## Create a gem

Generated file structure makes it very easy to create a CLI client gem. Just follow these steps:

1. Run `rake apipie:client` which creates app_name_client directory
2. Edit `app_name_client.gemspec` - add all neccessary info (remove TODOs) 
3. `git add app_name_client`
4. `rake -T` to see what you can do (build, install, release)
5. `rake build` to create .gem file in pkg directory (alternative is `gem build app_name_client.gemspec`)
6. Be happy

## OAuth

If you supply :oauth option client signs requests using OAuth 2-ledged protocol.

```ruby
module ForemanClient
  def self.client_config
    @client_config ||= { :base_url => "http://localhost:3001",
                         :oauth    => { :consumer_key    => 'katello',
                                        :consumer_secret => 'shhhh' } }
  end
end
```