# Main Structure
The application is divided into these main modules:

* System
* Sales
* Orders
* Invoices
* Admin
* Reports


The idea is that additional modules can be added as needed

The application is entered via a login form that takes the user to the main landing page: index.php, a page containing widgets with information, links, graphs etc from the different modules. 
Each module has its own landing page, titled according to this scheme: <modulename>_main.php
As of now these *_main.php - pages are located in the root folder, whereas the other files pertaining to the module is located in a sub folder of the **modules** folder, named after the module, e.g. modules/admin, modules/system etc. Each module has a sub folder for JavaScript-files. The landing page of the different modules can be reached from a top menu bar or from links in the widgets on the main landing page.

In addition to the modules folder, the root folder contains these other folders:
* **css** - stylesheets, also from 3rd party modules 
* **widgets** - files for the widgets on the main landing page
* **documents** - folders and files for user documents, profile photos etc
* **lang** - language files in the format "en_US.php", "nb_NO.php", "nn_NO.php", "fr_FR.php" etc, i.e. "<language code>_<COUNTRY CODE>.php". As per now, only the norwegian language is implemented, but all key words are written as elemnts in a php array, to make for easy implementation of different languages. only one language file needs to be translated. 
* **lib** - folders with 3rd party vendor files, like jQuery, jQuery UI and plugins for graphs, datatables etc.
* **install** - installation files(TO DO)
* **images** - icons and other images used by the application
* **classes** - a few common purpose php classes
* **charts** - php files that create charts for reports and widgets 

## Structural improvements
The folders classes, images, css and lang could/should be moved to each module folder, like the js folder. 

## The modules
Here is a quick overview of the main modules:

### modules/system
The system module contains functionality connected to login, data base connectivity etc.

### modules/sales
The Sales module contains functionality concerning sales operations, like registrering a sale, converting a lead to an opportunity (changing sales stage) etc.

### modules/orders
The Orders module contains functionality for handling orders, like sending out an order confirmation as an email with a pdf attachment, moving an ordner through different ordner stages etc. 

### modules/invoices
The Invoices module is not yet developed

### modules/admin
The Admin module contains functionality for creating, updating and deleting users, projects, sales stages, order stages, work places, departments, contacts, companies, etc

### modules/reports 
The Reports module is under development and Will contain different aggregations and detailed reports in tabular and graphical form, like sales per product, time unit and sales rep. 
