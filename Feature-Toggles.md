In the OBS there are two different types of [feature toggles](https://martinfowler.com/articles/feature-toggles.html) and two types of users.

## To beta, or not to beta, that is the question.
The OBS has users. Users can join our *"beta program"*. Users can decide by themselves if they want to be in beta or not in their settings. By default users are **NOT** in beta.

## Toggles

## Release Toggles
We put in-progress-features behind this type of toggle so we can have code in the master branch and deploy it to production, without it being enabled for *"normal"* users (users **NOT** in beta). Users in the beta will have those features enabled so they can collaborate with us on the direction of those.

Release toggles are supposed to go away once we declare a feature to be *"stable"*. Usually they are accompanied by a *feature release* like a blog posts, documentation updates, other marketing or maybe even a full OBS version release.

We are making use of the [feature gem](https://github.com/mgsnova/feature) to implement release toggles. 

## OPS Toggles 
We put a small sub-set of OBS features behind this type of toggle so the admin that deploys OBS can decide if they are available. This might be needed if a feature needs further configuration of external tools before it can work properly. Or a feature that we develop for a specific instance, like openSUSE only features.

OPS toggles are not supposed to be introduced very often, they usually stay around for a long time and they are default off. Being in beta has no influence on on OPS Toggles.

We are making use of our general `config/options.yml` to implement them. By adding a new key to `config/options.yml.example` and documenting how to enable it in the documentation. In the code we simply test for the existence of the key (`if CONFIG['my_awesome_feature']...end`).
