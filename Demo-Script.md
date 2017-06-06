Pre:

1. Set up four users:
    * A user with no e-mail notifications
    * A user with e-mail notifications, set to be sent immediately, and watching TBD
    * A user who can't modify anything, just view
    * A user who can only modify outages
2. Prepare e-mail, user name, and password cards for the four users
3. Set up a three application clusters, a database server, two load balancers (one for two clusters and the other for the other cluster), and a few applications running across the clusters. One of the clusters has redundancy
4. Set up some outages in the next few days, including:
    * one that doesn't cause an outage because of the cluster redundancy
    * one that is scheduled to be done before the demo is done, and that is watched by the 

Demo:
1. Engage in witty banter while distributing the login credentials to four assistants
2. Continue the witty banter while letting the assistants log in
3. When everyone logs in, they see that there are outages coming up via the calendar
4. Have the person who can modify outages, modify the start and end date of an outage. 
5. The person getting e-mail should get an e-mail about the new outage (we'll need a webmail account for that). Tell the others to refresh the page (if we haven't implemented a more immediate update of the notifications area)
4. Have the person who can modify outages take another server out of the redundant cluster, causing the service to now go out
5. The person getting e-mail should get an e-mail about the new outage. Tell the others to refresh the page (if we haven't implemented a more immediate update of the notifications area)
6. Have the person who can create a CI, build a two-server cluster behind the load balancer, and put an application on top of it
7. When the person gets the e-mail about the outage being overdue, have the CI-updater check the completed box, so everyone can see they get notified that it's done
8. Ask for feedback
9. Ask if they can introduce us to anyone else for feedback
