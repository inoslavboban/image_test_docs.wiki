Central Management Tool
Module: Personalized Products

CMT version: v. 5b0175

Date: 22 February 2016
Table of contents


Table of contents
Introduction
PP: Products
Scenario 1-1: Listing and Reordering Personalized Products
Scenario 1-2: Creating a new Personalized Product
Scenario 1-3: Editing an existing Personalized Product
Scenario 1-4: Removing a Personalized Product
PP: Groups
Scenario 2-1: Listing and reordering Product Groups
Scenario 2-2: Creating a new Product Group
Scenario 2-3: Editing an existing Product Group
Scenario 2-4: Removing a Product Group
PP: Config
Scenario 3-1: Configure settings
PP: Orders
Scenario 4-1: Viewing PP orders
Scenario 4-2: Refunding and reordering PP orders
Scenario 4-3: Downloading individual PP orders
Scenario 4-4: Downloading all PP orders




Introduction

Personalized Products (PP) are found within the Products tab on your CMT dashboard. 

You can use it to manage your Personalized Products, Product Groups and configure the location and appearance of the Personalized Products option in AMK (AlMighty Kiosk). 

Within Personalized Products there are three separate tabs:
Products
Groups
Config

The Products tab is used for listing, reordering, creating, editing and removing Personalized Products. The Groups tab is used for listing, reordering, creating, editing and removing Product Groups. Finally, the Config tab is used for configuring Personalized Products as they appear within AMK.

This guide will instruct you on using all of the aforementioned functionalities through a variety of use cases (scenarios), starting with Listing and reordering Personalized Products.



PP: Products
Scenario 1-1: Listing and Reordering Personalized Products



Navigate to the Personalized Products tab.

By default, you will be located on the Products tab within Personalized Products. This is the main Personalized Products screen in CMT. Here you’ll see listed all active and inactive PPs according to their respective Product Group along with some important information for each; specifically the following:
Name
Price
Active
Fulfilment
Last order date
Pickup time

Here you’ll be able to create a new PP and edit or remove previously existing ones.

You can also reorder PPs within their groups by placing the cursor on the leftmost pair of arrows and dragging them up or down. This can only be achieved if there are 2 or more products in a group.
Scenario 1-2: Creating a new Personalized Product




Navigate to the Personalized Products tab.

Click on New Personalized Product. A modal dialog box titled New Personalized Product should appear.






Fill in the following fields in the first section of the modal dialog box:


Input field
Mandatory
Type
Description / action
Name
Yes
text
Enter the name for a new PP.
Active
Yes
on/off toggle
Toggle on or off. Active products will be displayed in AMK.
Product group
Yes
drop-down menu
Choose the product group for a new PP.
Price
Yes
number
Enter price for a new PP.
Image
Yes
image file (jpeg, png, gif...) 
Upload image for a new PP that will be displayed in AMK.
Fulfilment
Yes
drop-down menu
Choose which location the product
will be shipped from.
Shippings
No
drop-down
menu
Choose shipping type.
Pos group
No
drop-down menu
Choose POS (point of sale) group for automatic customer billing.
Last order date
Yes
date
Specify the cut-off date for ordering the product via AMK. After the cut-off date the PP will stop being displayed as an option within AMK.
Pick up time
Yes
date
Specify when the product may be picked up.
Hermes
SKU
No
text
Enter product ID from Hermes.









Fill in the following fields in the Crop options section:


Input field
Mandatory
Type
Description / action
Bleed width
Yes
number
Specify width and height of the bleed area -  which extends beyond the trim edge and is not visible on the final product.
Bleed height
SA width
Specify width and height of the safe area (SA) - which may up being part of the final product, usually not within a desirable area (e.g. on a curve).
SA height
Render width
Specify width and height of the final, rendered image.
Render height
Min DPI
Specify the minimal DPI (dots per inch) measurement for the image.
Rotation
on/off toggle
Specify whether the image may be rotated.

	Pictorial representation of the bleed and safe areas:



Fill in the following fields in the Preview options section:


Input field
Mandatory
Type
Description / action
Template
Yes
image file (jpeg, png, gif...) 
Upload template image for the new PP.
Scale X
number
These parameters specify the image size on both axes.
Scale Y
Top
These parameters specify image location respective to the template.
Left
Perspective
This parameter specifies the rendering perspective.
Rotation X
These parameters specify image rotation on all three axes (in degrees) respective to the template.
Rotation Y
Rotation Z
Skew X
These parameters specify image skewing on both axes (in degrees).
Skew Y
Transform origin
text
Choose starting coordinate for placing the image within the template. 

This is used directly in CSS so it should either be a pixel value or a CSS positional property (e.g. top left).




	The following are pictorial examples of skew and rotation:

Skew
Rotation






Fill in the following fields in the Logo options section:


Input field
Mandatory
Type
Description / action
Enable logo
Yes
on/off toggle
Choose whether to include a logo overlay for the new PP.
Logo overlay
if logo is enabled
image file (jpeg, png, gif...) 
Upload logo overlay with transparent photo placeholder.
Top offset
if logo is enabled
number
Point coordinates used for specifying the image location within the logo overlay.
Left offset
if logo is enabled
Photo width
if logo is enabled
Specifies image size respective to the logo overlay.
Photo height
if logo is enabled


Pictorial representation of the top offset, left offset, photo width and photo height parameters:





If you’ve correctly filled in all the mandatory fields, the new Personalized Product should be listed among other existing PPs and within the specified Product Group.









Scenario 1-3: Editing an existing Personalized Product



Navigate to the Personalized Products tab.

Click on the Edit button by the PP you wish to edit. A modal dialog box titled Edit Personalized Product should appear.

Here you can edit your existing PP in the same manner as you created a new PP described in Scenario 1-2.

Click on the Update Merchandise button.

If you’ve correctly filled in all the mandatory fields, the changes made to the PP will be saved and should be reflected in the list (if visible).



Scenario 1-4: Removing a Personalized Product




Navigate to the Personalized Products tab.

Click on the Remove button by the PP you wish to delete.

A confirmation dialog box will appear asking you whether you are sure.

If you have chosen to delete the PP, it will automatically disappear and the change will be reflected in the list of PPs.





PP: Groups
Scenario 2-1: Listing and reordering Product Groups



Navigate to the Personalized Products tab.

Navigate to the Groups tab. Here you’ll see listed all active and inactive Product Groups.

Here you’ll be able to create a new Product Group and edit or remove previously existing ones.

You can also reorder PGs by placing the cursor on the leftmost pair of arrows and dragging them up or down. This can only be achieved if there are 2 or more existing product groups.








Scenario 2-2: Creating a new Product Group





Navigate to Personalized Products > Groups.

Click on New Product Group. A modal dialog box titled New Product Group should appear.












Fill in the following fields:

Input field
Mandatory
Type
Description / action
Name
Yes
text
Enter the name for a new PG.
Active
Yes
on/off toggle
Toggle on or off. Active PGs will be displayed in AMK. If the active parameter is off neither the PG nor the associated PPs will appear in AMK.
Image type
No
drop-down menu
Choose image type (width) to be displayed within AMK.
Image
No
image file (jpeg, png, gif...) 
Upload image for new PG that will be displayed in AMK.


If you’ve filled in all the mandatory fields correctly, the new Product Group should be listed among other existing PGs.


















Scenario 2-3: Editing an existing Product Group




Navigate to Personalized Products > Groups.

Click on the Edit button by the PG you wish to edit. A modal dialog box titled Edit Product group should appear.

Here you can edit your existing PG in the same manner as you created a new PG described in Scenario 2-2.

Click on the Update Group button.

If you’ve correctly filled in all the mandatory fields, the changes made to the PG will be saved and should be reflected in the list (if visible).
Scenario 2-4: Removing a Product Group





Navigate to Personalized Products > Groups.

Click on the Remove button by the PG you wish to delete.

A confirmation dialog box will appear asking you whether you are sure.

If you have chosen to delete the PG, it will automatically disappear and the change will be reflected in the list of PGs. It should also no longer be visible on the listing of Personalized Products. Note: this action will also delete all Personalized Products belonging to that Product Group.
PP: Config
Scenario 3-1: Configure settings 

Here you’ll be able to configure how Personalized Products as an option appear within AMK.










Navigate to Personalized Products > Config.

Fill in the following fields:

Input field
Type
Description / action
Image type
drop-down menu
Choose image type (width) to be displayed within AMK.
Image
image file (jpeg, png, gif...) 
Toggle on or off. Active PGs will be displayed in AMK. If the active parameter is false neither the PG nor the associated PPs will appear in AMK.
Position
number
Choose image type (width) to be displayed within AMK.


Click on Save in the bottom right corner. 

If you’ve correctly filled in all of the aforementioned fields, the changes made to the configuration will be saved and should be reflected within AMK.


PP: Orders
Scenario 4-1: Viewing PP orders



Navigate to the Guests tab on the main navigation bar. Within Guests, navigate to the PP orders tab. Here you’ll be able to list, view and download all orders sent via AMK.

Filter the orders you wish to list using the following parameters:
Cruise: choose the desired cruise according to cruise ID and time span
Fulfilment: choose whether the orders you wish to list should include shoreside or onboard fulfilled Personalized Products (see Scenario 1-2: Creating a new Personalized Product for an explanation of this parameter).





You may now inspect the filtered orders. The parameters shown for each order are the following:

Parameter
Description
Order ID
Unique identifier attached to each specific order.
Guest
Name and surname of the guest who ordered the products.
Date
Date when the order occurred.
Item
Items contained within the order. The number in the blue box specifies the total quantity of items specified on the bill. Note: this includes shipping, i.e. shipping is counted as an item in its own right.
Value
Total price to be paid by the guest.
Status
Current order status. This will always be set to “Queued personalized products” for Personalized Products.





Finally, by clicking on the Details button in the rightmost column, a dialog box including a POP (proof of purchase) document, order number, status and changes log should appear.




Scenario 4-2: Refunding PP orders




At the bottom of the aforementioned Details screen displaying the POP for a particular PP, you will encounter a Refund order button.

By clicking on that button a dialog box will appear asking you to confirm the refund.

If you choose to do so, the entire order will disappear from the list of PP orders and its status will be changed to canceled.

Scenario 4-3: Downloading individual PP orders
 
At the bottom of the aforementioned Details screen displaying the POP for a particular PP, you will also encounter a Download archive button. NOTE: by downloading an archive you automatically change its status to Authorized and it will disappear from the list of PP orders.

By clicking on that button a zipped archive will be downloaded. It is named according to this template: “year-month-day-hour-minute-second-personalized_products.zip”. The date in question is the exact order date.

The archive contains a folder named after the order ID of the order in question. It contains the following:





A Proof of purchase (POP) document as a .jpeg file.
Two .jpeg files per each item: one is the original photo and the other is cropped.
An XML file containing all the relevant information pertaining to the order.


Structure of the extracted zip file:



Structure of the XML file:




Scenario 4-4: Downloading all PP orders

In order to download all orders for a particular cruise and fulfilment setting (see Scenario 4-1: Viewing PP orders for further details) you should first position yourself to the Guests > PP orders tab.

Upon selecting the desired cruise and fulfilment you may click on Download archive:




By doing so you will accomplish the following:

Get a zip file containing each order separated into individual folders, each folder containing the documents described in Scenario 4-3: Downloading individual PP orders. 
Change the status of all downloaded orders into Authorized.
Remove all downloaded orders from the PP orders listing.

Note: orders with different cruise IDs or fulfilment settings will not be downloaded. In order to download those you must first filter them accordingly and then click on Download archive.
