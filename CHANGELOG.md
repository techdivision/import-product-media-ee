# Version 29.1.2

## Bugfixes

* Align source file headers with the declared MIT license

# Version 29.1.1

## Bugfixes

### Fix product media gallery cleanup logic
* Implement entity-specific product media gallery deletion and cleanup logic

# Version 29.1.0

## Features

### PHP 8.5 Compatibility

* Update dependencies
* Remove PHP 8.2 support
* Use the project-specific XML loader class instead of the one removed in `symfony/dependency-injection` v8

# Version 29.0.0

## Features

### PHP 8.1 Compatibility

* Update dependencies
* Add PHP ">=8.1" support
* Remove PHP 7.3 support

# Version 28.0.0

## Bugfixes

* Switch to latest  techdivision/import-product-ee 25.* and techdivision/import-product-media 26.* version as dependency

## Features

* Refactoring deprecated classes. see https://github.com/techdivision/import-cli-simple/blob/master/UPGRADE-4.0.0.md
* Prepare optimze performance cache
* PAC-541: Update composer with php Version ">=^7.3"

# Version 26.0.0

## Bugfixes

* None

## Features

* Add #PAC-72: Extend dedicated CLI command to delete existing videos (professional + enterprise edition)
* Add #PAC-75: Extend dedicated CLI command to replace existing videos (professional + enterprise edition)

# Version 25.0.0

## Bugfixes

* None

## Features

* Switch to latest techdivision/import-product-ee 23.* and techdivision/import-product-media 24.* version as dependency

# Version 24.0.0

## Bugfixes

* Fixed #PAC-130

## Features

* Switch to latest techdivision/import-product-ee 23.*

# Version 23.0.0

## Bugfixes

* None

## Features

* Add #PAC-47
* Switch to techdivision/import-product-ee 22.* and techdivision/import-product-media 23.* version as dependency

# Version 22.0.1

## Bugfixes

* None

## Features

* Make composer dependencies more generic

# Version 22.0.0

## Bugfixes

* None

## Features

* Add #PAC-73
* Switch to latest techdivision/import-product-media 20.* version as dependency

# Version 21.0.0

## Bugfixes

* None

## Features

* Add dynamic attribute loader functionality for #PAC-34

# Version 20.0.0

## Bugfixes

* None

## Features

* Switch to techdivision/import-product-ee 20.* and techdivision/import-product-media 20.* version as dependency

# Version 19.0.1

## Bugfixes

* None

## Features

* Add #PAC-34
* Extract dev autoloading

# Version 19.0.0

## Bugfixes

* None

## Features

* Switch to techdivision/import-product-ee 19.*

# Version 18.0.0

## Bugfixes

* None

## Features

* Add techdivision/import-cli-simple#216
* Switch to techdivision/import-product-ee 18.* and techdivision/import-product-media 19.* version as dependency

# Version 17.0.0

## Bugfixes

* None

## Features

* Switch to techdivision/import-product-ee 17.* and techdivision/import-product-media 18.* version as dependency

# Version 16.0.0

## Bugfixes

* None

## Features

* Switch to techdivision/import-product-ee 16.* and techdivision/import-product-media 17.* version as dependency

# Version 15.0.0

## Bugfixes

* None

## Features

* Switch to techdivision/import-product-ee 15.* and techdivision/import-product-media 16.* version as dependency

# Version 14.0.0

## Bugfixes

* None

## Features

* Use trait instead of implementing duplicated code from CE media subject 
* Move library specific DI identifiers from techdivision/import-product to thhis library
* Switch to techdivision/import-product-ee 14.* and techdivision/import-product-media 15.* version as dependency

# Version 13.0.0

## Bugfixes

* None

## Features

* Added techdivision/import-product-media#35
* Switch to techdivision/import-product-ee 13.* and techdivision/import-product-media 13.* version as dependency

# Version 12.0.0

## Bugfixes

* None

## Features

* Switch to techdivision/import-product-ee 12.* and techdivision/import-product-media 12.* version as dependency

# Version 11.0.0

## Bugfixes

* None

## Features

* Switch to techdivision/import-product-ee 11.0.* and techdivision/import-product-media 11.0.* version as dependency

# Version 10.0.0

## Bugfixes

* None

## Features

* Switch to techdivision/import-product-ee 10.0.* and techdivision/import-product-media 10.0.* version as dependency

# Version 9.0.0

## Bugfixes

* None

## Features

* Switch to techdivision/import-product-ee 9.0.* and techdivision/import-product-media 9.0.* version as dependency

# Version 8.0.0

## Bugfixes

* None

## Features

* Replace DI specific ActionInterfaces with generic ActionInterface in EeProductMediaProcessor
* Switch to techdivision/import-product-ee 8.0.* and techdivision/import-product-media 8.0.* version as dependency

# Version 7.0.0

## Bugfixes

* None

## Features

* Added techdivision/import-cli-simple#198

# Version 6.0.0

## Bugfixes

* None

## Features

* Switch to techdivision/import-product-ee 6.0.* and techdivision/import-product-media 6.0.* version as dependency

# Version 5.0.0

## Bugfixes

* None

## Features

* Switch to latest techdivision/import-product-media + techdivision/import-ee 5.0.* version as dependency

# Version 4.0.0

## Bugfixes

* None

## Features

* Switch to latest techdivision/import-product + techdivision/import-ee 4.0.* version as dependency

# Version 3.0.0

## Bugfixes

* None

## Features

* Compatibility for Magento 2.3.x

# Version 2.0.0

## Bugfixes

* None

## Features

* Compatibility for Magento 2.2.x

# Version 1.0.0

## Bugfixes

* None

## Features

* Move PHPUnit test from tests to tests/unit folder for integration test compatibility reasons

# Version 1.0.0-beta12

## Bugfixes

* None

## Features

* Add missing interfaces for actions and repositories
* Replace class type hints for EeProductMediaProcessor with interfaces

# Version 1.0.0-beta11

## Bugfixes

* None

## Features

* Configure DI to passe event emitter to subjects constructor

# Version 1.0.0-beta10

## Bugfixes

* None

## Features

* Refactored DI + switch to new SqlStatementRepositories instead of SqlStatements

# Version 1.0.0-beta9

## Bugfixes

* Fixed PHPUnit tests

## Features

* None

# Version 1.0.0-beta8

## Bugfixes

* Fixed PHPUnit tests

## Features

* Add SQL statement to load media gallery data by product SKU

# Version 1.0.0-beta7

## Bugfixes

* Fixed PHPUnit tests

## Features

* None

# Version 1.0.0-beta6

## Bugfixes

* None

## Features

* Refactor filesystem handling

# Version 1.0.0-beta5

## Bugfixes

* None

## Features

* Replace array with system loggers with a collection

# Version 1.0.0-beta4

## Bugfixes

* None

## Features

* Refactor to optimize DI integration

# Version 1.0.0-beta3

## Bugfixes

* None

## Features

* Switch to new plugin + subject factory implementations

# Version 1.0.0-beta2

## Bugfixes

* None

## Features

* Use Robo for Travis-CI build process 
* Refactoring for new ConnectionInterface + SqlStatementsInterface

# Version 1.0.0-beta1

## Bugfixes

* None

## Features

* Integrate Symfony DI functionality

# Version 1.0.0-alpha4

## Bugfixes

* None

## Features

* Refactoring for DI integration

# Version 1.0.0-alpha3

## Bugfixes

* None

## Features

* Implement add/update operation

# Version 1.0.0-alpha2

## Bugfixes

* Fixed typos

## Features

* Add Robo.li composer dependeny + task configuration

# Version 1.0.0-alpha1

## Bugfixes

* None

## Features

* Refactoring + Documentation to prepare for Github release
