We document our API with the tool [restility](https://github.com/openSUSE/restility). There is one [api.txt](https://github.com/openSUSE/open-build-service/blob/master/docs/api/api/api.txt) file in the following format.

## Headings
```
= Heading Level 1
== Heading Level 2
```

## Content
```
GET /about

  Get information about API.

XmlBody: about
XmlResult: about
```

Define a route with the HTTP verb in the front. 
```
GET /about
```
Add some description text (indented by 2 spaces).
```
  Description of the route.
```
Add an example XML (*XmlResult*) which is just to provide the user an example. This is just a file in the same directory as `api.txt` called `about.xml` in this case.
```
XmlResult: about
```
Add a XML schema file (*XmlBody*) in RelaxNG or XML Schema which is used for validating the XML received and sent. This is just a file in the same directory as `api.txt` called `about.rng` or `about.xsd`.
```
XmlBody: about
```

## Building the API docu
Call `make` in `docs/api/`. HTML output, including an index file, will be generated in `docs/api/html/`
