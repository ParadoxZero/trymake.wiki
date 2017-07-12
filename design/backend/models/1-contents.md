# Models #

Models represent the structure of how data is held by the application.
Models are used to implement the business logic. That is, we will create
functions which make use of models within the model itself.

> E.g: for a model Customer -> send_email()

> Sending email directly interferes with out model `Customer` hence
> it constitutes to our business logic. By defining it within the model
> we remove any distributed dependency that is, when we need to alter the
> customer model, all the changes related to functionality can be accessed
> from the model itself.

Models are present inside **Apps** in trymake.

In short, an *app* constitute to several related models. Additionally *apps* may
have several dependencies.

> E.g. The app `order_management` depends on `Customer`

**Apps** are a form of organisation used within trymake.

## Table of Contents ##

1. [Commons](1-commons)
2. [Complaints](2-complaints)
3. [Coupon](3-coupon)
4. [Customer](4-customer)
5. [Delivery](5-delivery)
6. [Order Management](6-order-management)
7. [Product](7-product)
8. [Staff](8-staff)
9. [User Interactions](9-user-interactions)
10. [Vendor](10-vendor)
