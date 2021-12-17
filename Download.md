# 0.1 Initial Release

## System Architecture

The front-end use by the customers let them:<br/><br/>
 * Search for items in the products database, using the products API.<br/>
 * Make payment and send the delivery data to the sensitive database.<br/>
 * Sign-up and login using the sensitive database.<br/>
 * They may also connect and switch to the admin front-end if they have the rights.<br/>
 * Their behavior data are registered in the analytic database.<br/><br/>

The front-end use by the admin let them:<br/><br/>
 * Check the analytic data through graphics stored in the analytic database.<br/>
 * Check the order made by the customers stored in the sensitive database.<br/>
 * Manage the sensitive database stored accounts.<br/>
 * Change the products of the products database.<br/>
 * There are no third parties applications involved and components are not reusable.<br/>
 * The multiple VPC and the firewall should secure all the data stored by the company.<br/>

## High-Level Design

The implementation of our Eletro-Shop website needs a system capable of accurately managing constantly changing data values, as customers need to receive the inventory of each product in real time.<br/>
Therefore, our website will need to use a client-api architecture in order to centralize the functions of our website, which will allow more reliable and efficient performance and a better user experience.<br/>
The server will need to be able to track the user's data in order to avoid any errors in delivery or package confirmation.

