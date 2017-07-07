# Order Manager



***
# Order Service



***
# Tool Service



***
# Transport Service

This service provides transport data concerning destination and ID of an object to deliver.

As soon as a smoothie is claimed, this service receives the necessary data via broker and saves it in MongoDB. From there, the information is read out regularly and sent to the browser of the carrier using AJAX.
There, the carrier is able to view all transport requests in a list and confirm delivery. If the delivery is confirmed, the corresponding record is deleted from the database.

***
# Workflow Manager



***
# Work Service
