it watches requests and responses to your application and generates the
documentation from this data. It's also able to save the requests/responses to
the yml file to be used for example purposes.

Usage: (for version <=0.0.6 use RESTAPI_RECORD instead of APIPIE_RECORD)

    # record examples
    APIPIE_RECORD=examples rails s

    # update params
    APIPIE_RECORD=params rails s

    # both
    APIPIE_RECORD=all rails s

It can be also used with functional tests like this:

    APIPIE_RECORD=all rake test:functionals

The documentation generated with recorded will be kept updated by the script
only until the disclaimer line is above the generated code - once you remove it
it's on your own. It's recommended to run without any unstaged changes, since
it's rewriting the code at the end to add the documentation.

You can specify what controllers/actions should not be touched by the recording
using config e.g.:

    config.ignored_by_recorder = %w[Api::PostsController#show Api::UsersController]

There is also new rake task to update apis from routes:

    rake apipie:update_from_routes

This task updates the api's even when the disclaimer line isn't there. However
it keeps your custom comments.