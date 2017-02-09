## Connecting to the big data servers

**Caution**

Working with the servers should be done by the machines in the lab. Accessing the servers from **outside** the university network (including eduroam), is only permitted by using a **VPN**, which you will have to request.
The system administrator **does not permit students to "tunnel" from unix4** to other servers. Although one can actually do so, the connection information may be reported to administration.

To connect to one of the servers, open a terminal and type:

`ssh username@cseebigd1`

or

`ssh username@cseebigd2`

Accept any fingerprint messages produced from authorization.


## Installing Anaconda

Initially your accounts in the servers will not have the required packages to analyze text. To make the installation process easier I have created a bash script for you to use (Python3.6).

Fetch the script using:

`wget https://raw.githubusercontent.com/CE807TextAnalytics2017/CE807Labs/master/cluster_script/ce807_libs.sh`

Run the script (**only once!**) using bash:

`bash ce807_libs.sh`

Wait for the installation to finish and remove the unnecessary install files:

`rm anaconda.sh ce807_libs.sh`

Log out from the server and log back in; test if the installation is successful:

`ipython`
