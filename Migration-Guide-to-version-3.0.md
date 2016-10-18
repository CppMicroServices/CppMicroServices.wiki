# Work in progress!

This list is work in progress and does not describe the final contents of the CppMicroServices 3.0.0 release.

***
This page lists the changes in the CppMicroServices 3.0.0 library.

## Terminology and Conceptual Changes

### Module => Bundle

The term *module* was replaced with *bundle* to better align with OSGi terminology. This affects file names, class names, and function names.

| 2.x | 3.0 |
|-----|-----|
| Module         | Bundle   |
| ModuleContext | BundleContext   |


### Statically linked bundles

...

## New features

### Project organization and infrastructure

 - Usage of C++11 features, requiring newer compiler versions (see the [README](../../blob/release-3.0.0/README.md))
 - Modularized source code layout for additional standard modules
 - Coverity scan

### API additions and changes

 - Extended bundle lifecycle
 - Automatic memory management of services via shared pointers
 - The `LDAPFilter` class can now match filter strings against bundle manifest headers
 - `Bundle` and `BundleContext` are returned to clients as value types
 - ...

## Breaking Changes

### Mandatory manifest file

Manifest files are now required for each bundle. This may change again in a follow-up release, making manifest
files optional for simple bundles.

 - TODO: makefile recipe to auto-generate `manifest.json`

## Changes in C++ classes

The top-level namespace has been changed from `us` to `cppmicroservices`. Symbols mentioned below for version 2.x are implicitly assumed to be prefixed with `us::`, whereas symbols for version 3.x are implicitly assumed to be prefixed with `cppmicroservices::`.

### Namespaces

Typically, a global search for `us::` and replace with `cppmicroservices::` should do the trick. A namespace alias like `using us = cppmicroservices` will also work.

| 2.x | 3.0 |
|-----|-----|
| us         | cppmicroservices   |
| ServiceConstants | Constants   |

### 2.x ServiceConstants namespace

The free functions in the `ServiceConstants` namespace were changed to const global variables in enclosed in the `Constants` namespace.

| 2.x                                                   | 3.0                                             |
|-------------------------------------------------------|-------------------------------------------------|
|const std::string& ServiceConstants::OBJECTCLASS()     | static std::string Constants::OBJECTCLASS       |
|const std::string& ServiceConstants::SERVICE_ID()      | static std::string Constants::SERVICE_ID        |
|const std::string& ServiceConstants::SERVICE_RANKING() | static std::string Constants::SERVICE_RANKING() |
|const std::string& ServiceConstants::SERVICE_SCOPE()   | static std::string Constants::SERVICE_SCOPE     |
|const std::string& ServiceConstants::SCOPE_SINGLETON() | static std::string Constants::SCOPE_SINGLETON   |
|const std::string& ServiceConstants::SCOPE_MODULE()    | static std::string Constants::SCOPE_MODULE      |
|const std::string& ServiceConstants::SCOPE_PROTOTYPE() | static std::string Constants::SCOPE_PROTOTYPE   |

### Any class

The `Any` class gained a new `std::string ToJson() const` function.

### LDAPFilter class

The `LDAPFilter` class gained a new `bool Match (const Bundle &bundle) const` function.

### MakeInterfaceMap class template

The `MakeInterfaceMap` class template now uses shared pointers:

| 2.x                                                   | 3.0                                  |
|-------------------------------------------------------|--------------------------------------|
| MakeInterfaceMap(Impl*)           | MakeInterfaceMap(const std::shared_ptr<Impl>& impl)      |
| MakeInterfaceMap(ServiceFactory*) | MakeInterfaceMap(const std::shared_ptr<ServiceFactory>&) |
| operator InterfaceMap ()          | operator InterfaceMapPtr ()                              |

## Changes in Macros

 - The `US_EXPORT_MODULE_ACTIVATOR` macro must not be used in executables any more. Use the new `US_EXPORT_EXECUTABLE_ACTIVATOR` macro instead.

## Removed functionality

- Custom namespace configuration
- Auto-load