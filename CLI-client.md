In earlier versions (<= 0.0.13), there was a simple client generator
as a part of Apipie gem. As more features and users came to Apipie,
more and more there was a need for changes on per project basis. It's
hard (or even impossible) to provide a generic solution for the client
code. We also don't want to tell you what's the rigth way to do it
(what gems to use, how the API should look like etc.).

Therefore you can't generate a client code directly by a rake task in
further versions.

There is, however, even better and more flexible way to reuse your API
documentation for this purpose: using the API the Apipie
provides in the generator code. You can inspire by
[Foreman API bindings](http://github.com/mbacovsky/foreman_api) that
use exactly this approach. You also don't need to run the service,
provided it uses Apipie as a backend.

And if you write one on your own, don't hesitate to share it with us!