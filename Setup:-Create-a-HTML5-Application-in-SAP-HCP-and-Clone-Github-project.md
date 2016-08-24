If you have successfully run through the setup of sapmentors/SITreg you can continue to setup the UI applications sapmentors/SITregParticipant and sapmentors/SITregOrganizer

The walkthrough is rougly the same for both applications. Thanks to the Blog of Raz Korn [Want to use GitHub as your Project Repository with SAP Web IDE?](http://scn.sap.com/community/developer-center/front-end/blog/2015/11/19/want-to-use-github-as-you-project-repository-with-sap-web-ide)

First create a HTML5 Application in SAP HANA Cloud Platform Cockpit. In this case we name it "sitregparticipant".

![HTML5 Applications](http://www.in-con.de/sapmentors/sitreg/sitregParticipant001.jpg)

![New Application](http://www.in-con.de/sapmentors/sitreg/sitregParticipant002.jpg)

![Create Application](http://www.in-con.de/sapmentors/sitreg/sitregParticipant003.jpg)

In this case we don't want to use the repository of SAP HCP but the repository of Github. So goto Github, open Project sapmentors/SITregParticipants and copy the Clone URL.

![Copy the Clone URL](http://www.in-con.de/sapmentors/sitreg/sitregParticipant004.jpg)

Open the new SAP HCP HTML5 Application in Edit Mode. You will be prompted to maintain the Git repository Data. Don't use the prompted values, because we want to clone the Github project. Copy the Clone URL into the field "Link" and jump with Tab into the next field. It will be filled automaticlly.

Now you have only to provide your Github User and Password, thats it.

![Connect Github Project](http://www.in-con.de/sapmentors/sitreg/sitregParticipant005.jpg)

