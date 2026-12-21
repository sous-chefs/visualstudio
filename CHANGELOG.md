# CHANGELOG for visualstudio

This file is used to list changes made in each version of visualstudio.

## [3.1.1](https://github.com/sous-chefs/visualstudio/compare/v3.1.0...v3.1.1) (2026-12-21)


### Bug Fixes

* require seven_zip with ISO archive support ([29b0060](https://github.com/sous-chefs/visualstudio/commit/29b0060de02f9659e31bcbf0555cc71eef170a24))

## [3.1.0](https://github.com/sous-chefs/visualstudio/compare/v3.0.5...v3.1.0) (2026-08-16)


### Features

* normalize scaffolding across all windowschefcookbooks repos ([cc91dfd](https://github.com/sous-chefs/visualstudio/commit/cc91dfdf1ffb93902c0f84f88fdca74b8800f0de))


### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#50](https://github.com/sous-chefs/visualstudio/issues/50)) ([820504c](https://github.com/sous-chefs/visualstudio/commit/820504c78fdad9a75e340b551f43161715fe24d9))
* enclose command in parentheses to prevent yaml parse error ([cc472cc](https://github.com/sous-chefs/visualstudio/commit/cc472cc236ad1d4934b1a0b38f46f3a13d56dd67))
* migrate to Policyfile and clean up checks ([#61](https://github.com/sous-chefs/visualstudio/issues/61)) ([7919486](https://github.com/sous-chefs/visualstudio/commit/7919486d0fa9ea4942c25623b164480a861ad3d0))
* output encoding 'handle is invalid' error in build script ([e41a7c0](https://github.com/sous-chefs/visualstudio/commit/e41a7c0c1cfaefe566443144ea7af3667a3f76d4))
* remove stray comma from .kitchen.appveyor.yml ([da7fcdb](https://github.com/sous-chefs/visualstudio/commit/da7fcdb69da9d7df5b74aa5e1ff78f7b1c0aad3b))

## [3.0.5](https://github.com/sous-chefs/visualstudio/compare/3.0.4...v3.0.5) (2025-10-16)


### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#50](https://github.com/sous-chefs/visualstudio/issues/50)) ([820504c](https://github.com/sous-chefs/visualstudio/commit/820504c78fdad9a75e340b551f43161715fe24d9))

## 3.0.0 - *2023-11-06*

* Update testing

## 2.0.2 - *2021-08-31*

* Standardise files with files in sous-chefs/repo-management

## 2.0.1 - *2021-06-01*

* Various Cookstyle fixes

## 2.0.0

* Support Chef 13, drop support for Chef 12.
* Fix VS 2015 Community package name.
* Use ServerRunner instead of SoloRunner for ChefSpec tests.
* Use Windows 2012R2 as target for both ChefSpec and Test Kitchen.
* Use Chef 13 for Test Kitchen since minitest-handler is incompatible with Chef 14.
* Standardize testing environment across repos.  (AppVeyor, Kitchen, Rake, etc.)
* Upgrade development dependencies.

## 1.2.0

* Default to VS 2015 Community Edition
* Add ability to specifiy installed features via install_items attributes.
* Add default_source URLs for VS 2013 and 2015, make source attribute optional.
* Add ability to specifiy download source on a per edition/version basis.
* [GH 58](https://github.com/daptiv/visualstudio/issues/58) Fix enable nuget package restore recipe idempotence.
* [GH 56](https://github.com/daptiv/visualstudio/issues/56) Fix architecture check.

## 1.1.0

* VS 2010 installation defaults to /q without needing an unattend.ini file.
* VS 2012 Update 5.
* VS 2015 Enterprise edition added.
* Product key is now configurable via a node attribute.
* Replaced Tailor with RuboCop and upgraded development dependencies.
* Fixed "Win32::Registry::Error".
* Added TravisCI build.

## 1.0.1

* Exit code 3010 (reboot required) should not fail Chef run
* Fix install_update minitest failure on VS 2015
* Fix VisualStudio 2015 installation error (WebSocket4NetV1) on Windows 2012R2
* Increase VSTO installation timeout from 10m to 30m

## 1.0.0

* Initial release to Chef SuperMarket

* * *

Refer to the [Markdown Syntax Guide](https://daringfireball.net/projects/markdown/syntax) for help with standard Markdown, and [Writing on GitHub](https://help.github.com/categories/writing-on-github/) for help with the GitHub dialect of Markdown.
