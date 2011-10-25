# REST API DOCUMENTATION TOOL

## What?

## Why?

## DSL design

### Resource Annotations

Path will be taken from routes declaration.

```ruby
api :version => "2", :desc => "this resource is..."
# models attributes can be described here
# specify which attributes are public (shown in api), all by default
params :id, :name
# specify params description, validation (?should be in model?)
param :name, :desc => "User first name..."
class UserController < ApplicationController...
```
### Method Annotations

URL path to methods will be taken from routes. 
HTTP operation can be taken from routes but some methods can support more than one.

Example for resource User:

```ruby
api :method => :get, :desc => "Get user resource. (one line method description)"
param :id, *validator*, :desc => "User identifier" [,:required => true, :multiple => false, :type => "integer"]
error :description => "User not found", :code => 404
error :description => "...", :code => 400 
doc "Get user with the specified id. (more complete documentation than method description)"
def show
  @user = User.find params[:id]
end

api :method => :post, :desc => "Create new user"
# additional parameter description can be used, this will be preferred
param :user # attributes taken from resource annotation
# OR can be overloaded like this:
param :user do
  param :name, /\w/, :required => true, :desc => "User name"
  # ...
end
doc "Create new user ... detailed description"
def create
  user = User.create!(params[:user])
end
```

*validator* can be one of

 * Type
 * regexp
 * enum
 * Proc
 * Hash description
