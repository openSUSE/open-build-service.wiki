OBS uses several strategies to authenticate incoming users:

- Basic Authentication
- What we call Proxy Mode/Access Manager
- Kerberos
- LDAP
- Local database

## Basic Authentication

https://en.wikipedia.org/wiki/Basic_access_authentication

It's found [here](https://github.com/openSUSE/open-build-service/blob/master/src/api/app/lib/authenticator.rb#L145)

## Proxy Mode/Access Manager

Its what we have on [our reference server](https://build.opensuse.org).

It works like this:

- We have an Auth Proxy sitting in front of the application. So every single requests hits the proxy first.
- The Auth Proxy ([configured here](https://github.com/openSUSE/open-build-service/blob/9d49d4fc3ce8d94cfe2e0b84a86c2ea381778403/src/api/config/options.yml.example#L34)) with the help of IDP will work out if the user is authenticated or not.
- If the IDP finds the user logged in, it will add a header into the request with the user login and redirect the browser to the application.
- If the IDP didn't find the user logged in, it will redirect the browser to the IDP login page.

![Pasted image 20230601155719](https://github.com/openSUSE/open-build-service/assets/2650/ff9bbce1-5212-4578-8184-c137982486e1)

We use it like [this](https://github.com/openSUSE/open-build-service/blob/762500370bebb840aa219bb077da0a14c41b7937/src/api/app/lib/authenticator.rb#L152C17-L152C17)

## Kerberos

https://en.wikipedia.org/wiki/Kerberos_(protocol)

We use it like [this](https://github.com/openSUSE/open-build-service/blob/84e5efcf27334ed26872620a45de9d21e2e099e1/src/api/app/lib/authenticator.rb#L112)

## LDAP

https://en.wikipedia.org/wiki/Lightweight_Directory_Access_Protocol

We use it like [this](https://github.com/openSUSE/open-build-service/blob/84e5efcf27334ed26872620a45de9d21e2e099e1/src/api/app/models/user.rb#L195)

## Future plans

We would like to replace our custom code with something else, probably with the [OmniAuth gem](https://github.com/omniauth/omniauth), which supports almost all authentications strategies listed here and would support modern authentication strategies like OAuth2, SAML, etc.