# Developer Documentation

## Main Structure
The application is divided into these main modules:

* System
* Sales
* Orders
* Invoices
* Admin
* Reports


The idea is that additional modules can be added as needed

The application is entered via a login form that takes the user to the main landing page: index.php
Each module has its own landing page, titled according to this scheme: <modulename>_main.php
As of now these *_main.php - pages are located in the root folder, whereas the other files pertaining to the module is located in a sub folder of the **modules** folder, named after the module, e.g. modules/admin, modules/system etc. Each module has a sub folder for JavaScript-files

Here is a quick overview of the main modules:

### modules/system
The system module contains functionality connected to login, data base connectivity etc.

### modules/sales
The Sales module contains functionality concerning sales operations, like registrering a sale, converting a lead to an opportunity (changing sales stage) etc.

### modules/orders
The Orders module contains functionality for handling orders, like sending out an order confirmation as an email with a pdf attachment, moving an ordner through different ordner stages etc. 


