_Work in progress_

***

This page lists the changes in the CppMicroServices 2.0.0 library.

## New features

 - Removed the base class requirement for service objects.
 - Improved compile time type checking when working with the service registry.
 - Added a new service factory class for creating multiple service instances based on [RFC 195 Service Scopes](http://www.osgi.org/Download/File?url=/download/osgi-early-draft-2013-03.pdf).
 - Added the utility class us::LDAPProp for creating LDAP filter strings fluently.

## Changes in C++ classes

 - us::ServiceReference is now a class template over the service interface type, e.g.
   `us::ServiceReference<MyInterface> ref = context->GetServiceReference<MyInterface>()`
 - us::ServiceRegistration is now a class template over the service interface type(s).
 - The template argument for the function template us_service_interface_iid should now be a plain type instead of a pointer type.
 - The first template argument for the class template us::ServiceTracker should now be

## Removed functionality

The free method std::ostream& operator<<(std::ostream& os, const us::Any& any) was removed because implicit type conversions to us::Any could lead to complications. Use us::Any::ToString() directly instead.