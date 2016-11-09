User Manual for the Le Crueset Magento Order Review Module.

The file of the module is app.zip it contains only the files which are used for the module,
in the structure for Magento.
### config.xml
### observer.php
### LeCrueset_OrderReviewTool.xml

# This user manual explains the module which deals with the creation of Customers Reviews for Orders which were created before a specified interval of days. The module structure is as follows:

## The module will send an email to those customers who completed an order after X days (this interval can be defined in the back-office).
Logic Explanation for the class LeCrueset_OrderReviewTool_Model_Observer:

### 1.Read an interval which is defined in the back-office(Admin->System->Configuration tab) and place it in the variable $orderInterval.
### 2.Calculate the matching date and place it in the variable $orderDateXDaysAgo
### 3.Filter all the orders with the created_date older than the variable $orderDateXDaysAgo 
### 4.Loop on all the matched orders
### 5.Send an email to those Customers, with a link to a page in the store which contains the Review Form
The customer will fill up the review form and submit it. The posted data will be entered to a new table which will hold the customer reviews. Imitate the magnto feature for the product review. 
->Short of time so not implemented
## The Reviews will sit as pending in the back-office where admins will be able to accept or discard
### 1.Imitate Magento basic feature for viewing the customer reviews where
 the administrator can confirm or not Under The admin panel:
Catalog->Reviews And Ratings->Pending Reviews
->Short of time so not implemented
## Add a view to the module that shows approved reviews randomly.
### 1.Imitate the Magento functionality for viewing the reviews randomly as in 
Catalog->Reviews And Ratings->Pending Reviews
->Short of time so not implemented