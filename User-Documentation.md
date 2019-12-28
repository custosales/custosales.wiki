# CustoSales User Documentation
* [Click here for Developer Documentation ](https://github.com/custosales/custosales/wiki/Developer-Documentation)

## Opening Page widgets
The opening page will look something like this:
![Front Landing Page](https://custosales.com/dev/custosales/docs/images/custosales_main_landing_page.jpg)

It consists of a configurable number of columns containing a configurable number of widgets.

## A brief description of each widget

### The Sales Widget
On the top left will be the Sales Widget, which will display links to your leads, opportunities, lost cases or whatever sales stages are defined by an administrator in the admin module, along with an item count. It will also list the name of the project they belong to in the heading, or "All projects" if a project is not selected.  

### The Orders Widget
Just below the Sales Widget is the default location of the Orders Widget. This lists the defined order stages along with a count of how many orders are in each stage. Click on an order stage to be taken to a list of all orders in that stage, e.g. all orders that have been invoiced. 

### The Callback Widget
The Callback Widget is located top center and displays a list of links to companies to be called.

### The Order Value Widget
This is located just below the Callback Widget and displays an overview of the total order value, so far this year, this month, this week and today. The icon for the daily sales changes as the value increases (will be configurable). 

## Graph Widgets

### Orders
This widget has drop down menues for displaying sales volume per year and order stage. It also has an option for displaying incoming cash flow from orders per month, which takes into account the number of credit days specified for each order. 

### Sales per Salesrep
This widget presents a graph of total sales per salesrep for a given year, if the logged in user has the role of supervisor ora dministrator. If not, The graph presents the sales per product for the user. The current year is displayed by default and can be changed through a dropdown menu showing years for which there are registered sales.

### Sales per time unit
This widget shows total sales per year, month, week or day. Default time unit is month. 