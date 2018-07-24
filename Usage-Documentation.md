Welcome to the Usage Documentation wiki page of the [`tng-gtk-common`](https://github.com/sonata-nfv/tng-gtk-common) repository.

This component's API is documented in a [Swagger 2.0 file](https://github.com/sonata-nfv/tng-gtk-common/blob/master/doc/swagger.json). The current version does not support any form of authentication, since it is supposed to work with the [API Gateway](https://github.com/sonata-nfv/tng-api-gtw/) component in fron of it.

The current version supports an `api_root` like `http://pre-int-sp-ath.5gtango.eu:32003`. We are using the [`sinatra`](http://sinatrarb.com/) way of representing `URL` parameters, i.e., `:api_root`, `:package_uuid`, etc.

For your convenience, this page is just the entry point to the remaining usage documentation pages.

* [Packages management](packages-management);
* [Services querying](services-querying);
* [Functions querying](functions-querying);
* [Other endpoints](other-endpoints);