## ROADMAP

### Overview

In order to use the OpenHIM you have to be a registered user with the relevant permissions:
A default super/admin user is provided when you first install run the OpenHIM

### user types:
Default admin user: 
`username: root@openhim.org
password: openhim-password`

NB: it is advised to change these as soon as you have installed the him to avoid abuse.

Other users:
Using the default admin user, you may create other users. these to may belong to the admin group or may belong to other groups. 

NB: Users that belong to the admin group are Super Users.

Purpose:

Users accounts are created in order to give users of the system an certain capabilities depending on the groups to which they belong. Users can access these capabilities through the OpenHIM console

### Differentiate from API clients:

Clients are a special kind of user that can route transactions through the OpenHIM via the API
further details  are provided in <link> this section </link>

### User Groups:

There are 2 kinds of group

1. The 'admin' group this one is the super user group that grants users all permissions
2. Then the rest are defined by the system administrator and in the channels, an admin can 
set whether the group has any the Roles below.

### Roles

The roles are pretty self explanatory and are listed below with some brief explanations.

1. Can view channel transactions
2. Can view channel transaction bodies - bodies may contain private patient data
3. Can re-run transactions. - this needs to be done with good reason because it may cause downstream duplicates and data corruption.


### Walk through and examples


