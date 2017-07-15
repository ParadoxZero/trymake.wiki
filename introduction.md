# Introduction #

## About Trymake ##

Trymake is based on `python-django`.  
It it split into different modules functionwise.

Important note is that there are majorly two different segments.

- [App](#app)
- [Website](#website)

### App

**App** contains different Django Apps which makes up different features, that is they provide the models and related functions that will be used to implement the features.

E.g.
> Feature -> Send Email to customer.  
> It is implemented as a function in customer model.

The different apps that make up `trymake.apps` are:

- [Commons](#commons)
- [Complaints](#complaints)
- [Coupon](#coupon)
- [Customer](#customer)
- [Delivery](#delivery)
- [Order Management](#order-management)
- [Product](#product)
- [SMS Manager](#sms-manager)
- [Support Staff](#support-staff)
- [User Interactions](#user-interaction)
- [Vendor](#vendor)

### Website

Website is the Django app that makes up the website. The apps present in website provided views and other facilities and constitute to a website which uses `trymake.app` packages to create a functional user facing application.

There are no models in it. Only views and forms.

There are 4 **apps** within `trymake.website`: 

- [Core](#core)
- [Store](#store)
- [Vendor Panel](#vendor-panel)
- [Staff Panel](#staff-panel)

 
## Dependencies

Trymake has a lot of internal and external dependencies. This section declares those dependencies.

### External Dependencies

> Trymake is based on Python3.6.  
> Anything bellow 3.6 is **untested and unsupported.**

As can be seen from `requirements.txt` trymake depends on lot of external python packages.
They are:
* Django v1.11.2
* rboto3 v1.4.4 : Python wrapper for AWS APIs
* django-storages v1.6.2 : To offload media to cloud
* mysqlclient v1.3.10 : MySQL database driver
* s3transfer v0.1.10 : Django storages backend for S3 transfer
* pycountry v17.5.14 : Used to populate State and country models
* social-auth-app-django v1.2.0 : Social authentication
* pillow v4.2.1 : Image Storing and manupulation
* pyotp v2.2.6 : To generate and verify OTPs

### Internal Dependencies

Apps within Trymake are dependent on each other.
The Dependency is mentioned below.

#### Independent Apps

These Apps do not depend on any other `trymake.apps` modules.

- [Commons](models#commons)
- [Customer](models#customer)
- [Product](models#product)
- [Support Staff](models#support-staff)

#### Dependent Apps

These apps depend on other app within `trymake.apps`

##### [Delivery](models#delivery)
- [Customer](models#customer) : `State`
- [Product](models#product) : `Product`

#### [Vendor](models#vendor)

- [Delivery](models#delivery) : `DeliveryMode`
- [Product](models#product) : `Product`


##### [Order Management](models#order-management)

- [Customer](models#customer) : `Customer`
- [Product](models#product) : `Product`
- [Vendor](models#vendor) : `Vendor`,`Stock`

##### [Complaints](models#complaints)

- [Order Management](models#order-management) : `Order`
- [Support Staff](models#support-staff) : `Staff`

##### [Coupon](models#coupon)
- [Order Management](models#order-management) : `Order`

##### [User Interaction](models#user-interaction)

- [Customer](models#customer) : `Customer`
- [Product](models#product) : `Product`
- [Order Management](models#order-management) : `Order`


