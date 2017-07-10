# Data Analysis Service

This service works like a Data Warehouse. It helps to analyse the data and calculate statistics.

# Order Manager

The Order Manager receives orders and allocates them an ID. It also starts the workflow (at the Workflow Manager).

***
# Order Service

This service helps to configurate a smoothie and is responsible for triggering an orders.

***
# Payment Service

This service is responsible for the process of paying for an order.

***
# Rating Service

The Rating Service provides the customers with a way to rate their smoothie.

***
# Stock Service

The Stock Service monitors the stock of inventory and automatically triggers an order if the stock becomes too low.

***
# Transport Service

This service provides transport data concerning destination and ID of an object to deliver.

As soon as a smoothie is claimed, this service receives the necessary data via broker and saves it in MongoDB. From there, the information is read out regularly and sent to the browser of the carrier using AJAX.
There, the carrier is able to view all transport requests in a list and confirm delivery. If the delivery is confirmed, the corresponding record is deleted from the database.

***
# Workflow Manager

The Workflow Manager is responsible for managing the production process. It controls how a product is manufactured.
You can model it using BPMN.

***
# Work Service

This service shows the manufacturers how to create a certain smoothie.