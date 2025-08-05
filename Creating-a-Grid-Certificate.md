To create a grid certificate, go to this page [https://ca.cern.ch/ca/](https://ca.cern.ch/ca/), and create a new grid certificate.

Before proceeding also check the items under the title **"Basic requirements for using the Grid"** in the following page:
[https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookStartingGrid ](https://twiki.cern.ch/twiki/bin/view/CMSPublic/WorkBookStartingGrid )

Then follow the explanations that are given in the link above under the title **"Obtaining and installing your Certificate"**, to setup it in your terminal and in your browser.

You may be asked to enter information such as your first name, last name, and email address.
You will be required to create a password → Do not forget this **password**, because you will use it to open files such as **.p12** or **.pem**.

***

Open a new terminal and create a directory named **.globus** using **mkdir**, then go into this directory and type the following commands in order:
 

     openssl pkcs12 -in mycert.p12 -clcerts -nokeys -out usercert.pem

***


     openssl pkcs12 -in mycert.p12 -nocerts -out userkey.pem

***


     chmod 400 userkey.pem

***


     chmod 444 usercert.pem


When finished, two text files named **userkey.pem** and **usercert.pem** will have been created inside the **.globus directory.**

Go to this page: 
    
     https://cafiles.cern.ch/cafiles/certificates/Grid.aspx 

and then;

Click on the following links to install the CERN Root Certification Authority 2 certificate(s) in Mozilla Firefox. 

When the "Downloading Certificate" message appears, click Ok. 

[CERN Root Certification Authority 2 Certificate]

    https://cafiles.cern.ch/cafiles/certificates/CERN%20Root%20Certification%20Authority%202.crt


Click on the following links to install the CERN Grid Certification Authority certificate(s) in Mozilla Firefox.
When the **"Downloading Certificate"** message appears, make sure to select all the options **"trust this CA to identify websites"**, **"trust this CA to identify mail users"** and **"trust this CA to identify software developers".**

[CERN Grid Certification Authority (1) Certificate]

    https://cafiles.cern.ch/cafiles/certificates/CERN%20Grid%20Certification%20Authority(1).crt

By this stage, you should have 3 certificates. You need to import these certificates into your browser. I used Firefox.

Open Firefox, go to;

**Settings -> Privacy & Security -> Certificates section,**

Click on **“View Certificates”** and import your **myCertificate.p12 **file under the **“Your Certificates” tab**, then

Go to the **“Authorities” tab** and import **CERN Grid Certification Authority Certificate and CERN Grid Certification Authority Certificate1 **here,

 
After clicking OK, close and restart Firefox.

***

If you have successfully imported your certificate into your browser, the page should open when you click this link:
     https://cmsweb.cern.ch/das/ 


For ```voms-proxy-init -voms cms``` to work properly, you must visit the following website:
     https://twiki.cern.ch/twiki/bin/view/CMSPublic/SWGuideLcgAccess

Then go to the AUP section and follow the instructions at:

     https://cms-auth.cern.ch/


You must accept the usage policy there.

***




Open a new terminal and log in to lxplus using: 

```ssh username@lxplus.cern.ch```


**Create a new directory named .globus with mkdir and enter it using cd**


Open another terminal (**without lxplus login**), go to the directory where your certificate is located. You will transfer your downloaded certificate (the one with .p12 extension) to lxplus using the following command:


     scp -r myCertificate.p12 username@lxplus.cern.ch:~/.globus/

(It will ask for your password — this is the password you set when creating your certificate)

Then switch back to the terminal where you are **logged in to lxplus**. Your certificate should now be transferred to the **.globus directory** (use ls to check).


While in the .globus directory, run the following command (you are now on lxplus, so you no longer need the other terminal):


     openssl pkcs12 -in myCert.p12 -clcerts -nokeys -out $HOME/.globus/usercert.pem


Enter your certificate password.Then run this command:

     openssl pkcs12 -in myCert.p12 -nocerts -out $HOME/.globus/userkey.pem

It will ask for a password 3 times (your certificate password).

Run the command:

     chmod go-rw $HOME/.globus/userkey.pem

Then type ```ls```. You should now see 3 files in the **.globus directory**:

**myCertificate.p12, userkey.pem, and usercert.pem**


Use the ```cd``` command to exit the current directory and return to your home directory.

Run the command:

     grid-proxy-init -debug -verify

Enter your certificate password. In the end, it should say:
Proxy verify OK!

***
Run the command:

     voms-proxy-init -voms cms

Enter your certificate password — this is the part needed for the **VO (Virtual Organization)**.

After running the **voms-proxy-init -voms cms** command, you should see the following message if everything was successful:


```Remote VOMS server contacted successfully.```

```Created proxy in /......```

```Your proxy is valid until DATE```

     

This means your proxy has been created and is valid until the indicated date and time.

