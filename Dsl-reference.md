Resource Description
--------------------

You can describe a resource on controller level. The description is introcudes by calling
`resource description do ... end`.

Inheritance is supported, so you can specify common params for group of controlelrs in their parent
class.

The following keywords are available (all are optional):

##### resource_id
How will be the resource referenced in Apipie (paths, `see` command etc.), by default `controller_name.downcase` is used.

##### name
Human readable name of resource. By default `class.name.humanize` is used.

##### short (also short_description)
Short description of the resource (it's shown on both list of resources and resource details)

##### desc (also description and full_description)
Full description of the resource (shown only on resource details)

##### param
Common params for all method defined in controller/child controllers.

##### api_base_url
What url is the resource available under.

##### api_versions (also api_version)
What versions does the controller define the resource. (See [Versionsing](wiki/Versioning) for details.)

##### formats
request / response formats.

##### error
Describe each possible error that can happen what calling all
methods define in controller. HTTP response code and description can be provided.

##### app_info
In case of versioning, this set's app info description on per_version basis.

#### Example:

```ruby
resource_description do
  short 'Site members'
  path '/users'
  formats ['json']
  param :id, Fixnum, :desc => "User ID", :required => false
  param :resource_param, Hash, :desc => 'Param description for all methods' do
    param :ausername, String, :desc => "Username for login", :required => true
    param :apassword, String, :desc => "Password for login", :required => true
  end
  api_version "development"
  error 404, "Missing"
  error 500, "Server crashed for some <%= reason %>"
  description <<-EOS
    == Long description
     Example resource for rest api documentation
     These can now be accessed in <tt>shared/header</tt> with:
       Headline: <%= headline %>
       First name: <%= person.first_name %>

     If you need to find out whether a certain local variable has been
     assigned a value in a particular render call, you need to use the
     following pattern:

     <% if local_assigns.has_key? :headline %>
        Headline: <%= headline %>
     <% end %>

    Testing using <tt>defined? headline</tt> will not work. This is an
    implementation restriction.

    === Template caching

    By default, Rails will compile each template to a method in order
    to render it. When you alter a template, Rails will check the
    file's modification time and recompile it in development mode.
  EOS
end
```


Method Description
------------------

Then describe methods available to your API.

##### api
Say how is this method exposed and provide short description.
The first parameter is HTTP method (one of :GET/:POST/:PUT/:DELETE).
The second parameter is relative URL path which is mapped to this
method. The last parameter is methods short description.
You can use this +api+ method more than once for one method. It could
be useful when there are more routes mapped to it.

##### api_versions (also api_version)
What version(s) does the action belong to. (See [Versionsing](wiki/Versioning) for details.)

##### param
Look at Parameter description section for details.

##### formats
Method level request / response formats.

##### error
Describe each possible error that can happen what calling this
method. HTTP response code and description can be provided.

##### description
Full method description which will be converted to HTML by
chosen markup language processor.

##### example
Provide example of server response, whole communication or response type.
It will be formatted as code.

##### see
Provide reference to another method, this has to be string with
controller_name#method_name.

#### Example:

```ruby
api :GET, "/users/:id", "Show user profile"
error :code => 401, :desc => "Unauthorized"
error :code => 404, :desc => "Not Found"
param :session, String, :desc => "user is logged in", :required => true
param :regexp_param, /^[0-9]* years/, :desc => "regexp param"
param :array_param, [100, "one", "two", 1, 2], :desc => "array validator"
param :boolean_param, [true, false], :desc => "array validator with boolean"
param :proc_param, lambda { |val| 
  val == "param value" ? true : "The only good value is 'param value'."
}, :desc => "proc validator"
description "method description"
formats ['json', 'jsonp', 'xml']
example " 'user': {...} "
see "users#showme"
def show
  #...
end
```

Parameter Description
---------------------

Use `param` to describe every possible parameter. You can use Hash validator
in cooperation with block given to param method to describe nested parameters.

##### name
The first argument is parameter name as a symbol.

##### validator
Second parameter is parameter validator, choose one from section [Validators](wiki/Validators)

##### desc
Parameter description.

##### required
Set this true/false to make it required/optional. Default is optional

##### allow_nil
Set true is 'nil' can be passed for this param.

#### Example:

```ruby
param :user, Hash, :desc => "User info" do
  param :username, String, :desc => "Username for login", :required => true
  param :password, String, :desc => "Password for login", :required => true
  param :membership, ["standard","premium"], :desc => "User membership"
end
def create
  #...
end
```
