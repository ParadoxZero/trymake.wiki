# Users and Use cases

Trymake has divided it's user space into three:

- Customers
- Vendors
- Staff

Each users access the site through different interface and have access
to different features.

#### Privileges

Each types of users will have certain privileges regarding models.
It can be represented using a **privilege tables**.

###### Privileges and their meanings ######

| Name  | Description                   |
|------ | ----------------------------- |
| None  | Model cannot be accessed      |
| Read  | Model values can be read      |
| Field | Only some field can be edited |
| Edit  | Model values can be edited, but cannot be created or deleted |
| Full  | Model can be created or deleted |

#### Features

Features are always tied to a model.

That is, a feature will always be an **activity** that can be performed
on a **Model**.

> E.g. Send Email to user.

We will implement the features onto the corresponding **Model**.

Features will be described by

- Specifying the Model
- Specifying the activity
- Providing the activity details

For example:
>
>  **order:**
>   - Email customer:
>       Email using predefined template.... ( more details )


## Customer

TODO

## Vendor

Vendors are the store owners who are selling their products using,
trymake.


#### Privileges

| Model name        | permission level  |
| ----------------- | ----------------- |
| Orders            | Field             |
| Stock             | Edit              |
| Vendor            | Edit              |
| DeliveryOptions   | Full              |
| ReturnPolicy      | Full              |

Vendors will interact with trymake using special segment called,
vendor panel.

Vendor panel will be a interactive admin panel that will contain options
to control **models**.

### Features of vendor panel

#### Orders

- **View order:**

    Order can be viewed by the vendor.
    All order items can be viewed.
- **Change order status:**

    Only possible way to change it is to increment:
    The order of different status is:

    1. Processing
    2. Shipped
    3. Completed

    Other than that, there must be an option to **Reject** an order.
- **Email customer:**

    Only predefined email templates can be used. Vendor
    can only input the values of certain fields in email.

#### Stock

- View Stock
- Edit price
- Edit stock of item
- Add/Edit discounted price
- Change return policy

#### Vendor

- View profile
- Edit profile

#### Delivery Modes

- **Create delivery mode**

    Delivery mode can be of two types:
    - Flat rate -> The delivery charge will always be same
    - Zone based -> Different zones will have different rate

    **Creating Flat rate**

    - Set name
    - Select `Flatrate`
    - Set amount

    **Creating Zone based**

    - Set name
    - Select `Zone based`
    - Add Zone
         - Enter Zone name
         - Enter zone cost
         - Select states in zone.
            While selecting states, only show states which are
            not yet present in any zones related to the **delivery mode**

- **Edit delivery mode**
    - Change name
    - Change the pricing
    - Add/Delete delivery zones
    - Add/delete states from delivery zones

- **Delete Delivery mode**

#### Return Policy

- Add return policy
- Edit return policy
- Delete return policy

#### Misc

- In case a stock item exists which is not linked to a delivery method,
or a return policy. **That item will not be displayed in store**.
Hence, the vendor should be notified if any such stock item exist.

- A form to submit request for new product addition.

    The form will contain product details.

    It will be reviewed by staff and if it's a new product, it
    will be created else rejected.

    > #Todo Build an in-app rejection and reapplication backend

- A form to request stocking for an existing product.


