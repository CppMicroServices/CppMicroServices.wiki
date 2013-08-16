***
_Work in progress_
***

This page lists the changes in the CppMicroServices 2.0.0 library.

## New features

 - Removed the base class requirement for service objects.
 - Improved compile time type checking when working with the service registry.
 - Added a new service factory class for creating multiple service instances based on [RFC 195 Service Scopes](http://www.osgi.org/Download/File?url=/download/osgi-early-draft-2013-03.pdf).
 - Added the utility class [us::LDAPProp](http://cppmicroservices.org/doc_latest/classLDAPProp.html) for creating LDAP filter strings fluently.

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

## Removed functionality

The free method std::ostream& operator<<(std::ostream& os, const us::Any& any) was removed because implicit type conversions to us::Any could lead to complications. Use us::Any::ToString() directly instead.