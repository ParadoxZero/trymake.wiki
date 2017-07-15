# Introduction #

This wiki is organized in a simple structure.  
The table of contents available in [home](home), it will show all pages and in order.

## About Trymake ##

Trymake is based on `python-django`.  
It it split into different modules functionwise.

Important note is that there are majorly two different segments.

- [App](#App)
- [Website](#website)

## App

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

##Website

Website is the Django app that makes up the website. The apps present in website provided views and other facilities and constitute to a website which uses `trymake.app` packages to create a functional user facing application.

There are no models in it. Only views and forms.

There are 4 **apps** within `trymake.website`: 

- [Core](#core)
- [Store](#store)
- [Vendor Panel](#vendor-panel)
- [Staff Panel](#staff-panel)

 