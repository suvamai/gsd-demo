# Marketing Selections

## List Rental Purpose: 
List Rental is the process of one non-profit renting name and address records from another organization for use in acquisition mailings. List Rental Fulfilment is the process of facilitating the rental process by interpreting the customer requirements, querying the DMI database, applying necessary suppressions, and delivering the final donor list in a csv format to the customers. It's a detailed report of donors sent to our customers in csv format with columns  Donor ID, First Name, Last Name, Address Line 1, Address Line 2, City, State, ZIP Code. 

### Acquisition Summary
Sometimes organisation wants to run the acquisition campaign in order to acquire the new donors and add them to the existing donor database. Organizations rents the list of name and address records from other NPO organizations which have same goals as theirs to send the donor details to them.

### Acknowledgement Summary
We create a donor list for all the  donors who have donated in the past 1 week, while keeping in mind the particular donor flags.

### Cultivation Summary
In here we generally target the donors who have some history of the donation but there are not regular donors, we send out mails to them to get their attention and if possible get them in the sustained donor category or major donor category. So whenever an organizations need those kind of donors the request is send to other organization for the donor list. 


### List Rental Fulfilment Summary
We create list rental fulfilment report, it's nothing but a targeted donor mailing list. Whenever customers want to run a campaign and want donor list filtered out according to the campaign need, they contact us to get the donor details from the particular client.

## Process for Donor Selection:
Before we start creating the list we create a work order. In order to create the list rental we get a request from the customer. The request originally comes via email, but the technical work begins when a Jira ticket with all the requirements and also the client name is made available.

We query the DMI database in order to create the rental list. The DMI database has client physical file members (like partitions) which we use to identify the client/database to use for a particular query. Example: c00m71d from Mercy Ships.

In particular clients' DMI database there is data for all kind of donors for all demographics, while creating the list we have to suppress the data according to the needs of the customers and predefined client suppression.

Client suppression has higher priority, if customer wants the data which is suppressed by the client's list rental fulfilment rules, then it has to suppressed and not at all be shared with the customer.

Once we have the donor list with all the suppressions, we can submit the work in the work order system and deliver the CSV file to the customers.