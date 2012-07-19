If you provide enough info about your API, you can generate simple CLI client. It is rather skeleton but sufficient for simple use. There is rake task for it: <tt>rake restapi:client</tt>.

This task create directory named *app_name_client* with client files.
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

1. Run `rake restapi:client` which creates app_name_client directory
2. Run `bundle gem app_name_client` and respond 'n' to all questions
3. Add `require 'app_name_client/version'` to `lib/app_name_client.rb'
4. [optional] Add new line `gemspec` to your `Gemfile` and move all dependencies to `app_name_client.gemspec`, for each gem add line `gem.add_runtime_dependency 'gem_name', 'gem_version'`
5. Edit `app_name_client.gemspec` - add all neccessary info (description, summary, author...) 
6. `git add app_name_client`
7. `rake -T` to see what you can do (build, install, release)
8. `rake build` to create .gem file in pkg directory (alternative is `gem build app_name_client.gemspec`)
9. Be happy

