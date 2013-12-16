***
_Work in progress_
***

This page lists the changes in the CppMicroServices 2.0.0 library.

## New features

 - Removed the base class requirement for service objects.
 - Improved compile time type checking when working with the service registry.
 - Added a new service factory class for creating multiple service instances based on [RFC 195 Service Scopes](http://www.osgi.org/Download/File?url=/download/osgi-early-draft-2013-03.pdf).
 - Added [ModuleFindHook](http://cppmicroservices.org/doc_latest/structModuleFindHook.html) and [ModuleEventHook](http://cppmicroservices.org/doc_latest/structModuleEventHook.html) classes.
 - Added [Service Hooks](http://cppmicroservices.org/doc_latest/MicroServices_ServiceHooks.html) support.
 - Added the utility class [us::LDAPProp](http://cppmicroservices.org/doc_latest/classLDAPProp.html) for creating LDAP filter strings fluently.
 - Added support for getting file locations for writing persistent data via [us::ModuleContext::GetDataFile(const std::string&)](http://cppmicroservices.org/doc_latest/classModuleContext.html#a3a90d104a1334b8fe644671b476bd9ce).

## Changes in C++ classes

 - [us::ServiceReference](http://cppmicroservices.org/doc_latest/classServiceReference.html) is now a class template over the service interface type. Example:
   `us::ServiceReference<A> ref = context->GetServiceReference<A>()`
 - [us::ServiceRegistration](http://cppmicroservices.org/doc_latest/classServiceRegistration.html) is now a class template over the service interface type(s). Example:
   `us::ServiceRegistration<A,B> reg = context->RegisterService<A,B>(service)`
 - The template argument for the function template [us_service_interface_iid](http://cppmicroservices.org/doc_latest/group__MicroServices.html#ga25c4c450fe74d9f7b0eecc17827e649b) should now be a plain type instead of a pointer type, e.g. `us_service_interface_iid<A>()` instead of `us_service_interface_iid<A*>()`.
 - The requirements for the template arguments of the class template [us::ServiceTracker](http://cppmicroservices.org/doc_latest/classServiceTracker.html) changed. The first one should now be a plain type instead of a pointer type and the second one is a type traits class for the tracked type, see [us::TrackedTypeTraitsBase](http://cppmicroservices.org/doc_latest/structTrackedTypeTraitsBase.html):
   `us::ServiceTracker<A> tracker(context)`
 - Many methods returning or expecting a `std::list` to return a list of objects now return a `std::vector` instead.
 - The [objectClass](http://cppmicroservices.org/doc_latest/namespaceServiceConstants.html#a0e099b4cc3cf6e80301486024950b262) service property now expects a `std::vector<std::string>` instead of a `std::list<std::string>`.
 - The [GetModules](http://cppmicroservices.org/doc_latest/classModuleRegistry.html#a866b423bc00b20d1534b8f9a5a4f8edc) and [GetLoadedModules](http://cppmicroservices.org/doc_latest/classModuleRegistry.html#a6621afe88517e51be6307cf091ac3211) methods of the [us::ModuleRegistry](http://cppmicroservices.org/doc_latest/classModuleRegistry.html) class now return a `std::vector` instead of taking a reference as an argument.
 - Typedefs ending with a *T* have been removed to end with *Type* instead. E.g. `TrackedT` was renamed to `TrackedType`.

## Removed functionality

The free method `std::ostream& operator<<(std::ostream& os, const us::Any& any)` was removed because implicit type conversions to `us::Any` could lead to complications. Use `us::Any::ToString()` directly instead.