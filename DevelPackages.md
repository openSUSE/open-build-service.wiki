The name is confusing but `DevelPackage` stands for the package where the development happens.

A good example is the association between [openSUSE:Factory/vim](https://build.opensuse.org/package/show/openSUSE:Factory/vim) and [editors/vim](https://build.opensuse.org/package/show/editors/vim).
The project `openSUSE:Factory` includes the package `vim` but, in reality, all the development and collaboration happens on `editors/vim`. That's why we call `editors/vim` the `DevelPackage` (might be named as `DevelopmentPackage`).

DevelProject is "deprecated" according to [this line](https://github.com/openSUSE/open-build-service/blob/a7cc5d54530b5c343c4aca250441187607db0382/src/api/app/models/project.rb#L62) so we focus on DevelPackage only.

# How to set up a development package?

`osc -H setdevelproject openSUSE:Factory vim editors vim`