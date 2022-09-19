We have created an [Amazon Machine Image (AMI)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AMIs.html) that can be used to launch Amazon Web Services server instances to run Kraken2. We aim to provide instructions here that will allow a bioinformatics beginner to use this to run Kraken2 on metagenome samples, but this is currently a work in progress. Please get in touch with [Robyn Wright](mailto:robyn.wright@dal.ca) with any questions. There are also general metagenome and other microbiome analysis tutorials on [Microbiome Helper](https://github.com/LangilleLab/microbiome_helper/wiki) and there is also a [Microbiome Helper google group](https://groups.google.com/forum/#!forum/microbiome-helper) where you can also ask questions.

Please note that we are not affiliated with Amazon in any way and will not be getting paid for you following these instructions or when you use a server instance that requires payment. Creating the AMI through Amazon Web Services was the easiest way for us to make a server available that has everything necessary pre-installed, and will allow you to have the RAM for running some of the larger databases. Also note that you will need to increase the available RAM from what is available by default if you wish to run the largest NCBI RefSeq Complete V205 database. My best recommendation is to first try following the instructions as they are here, and to contact Amazon to request any increases required - I have found them to be helpful, knowledgable and quick to respond. 

# Creating an Amazon Web Services account

Click [here](https://aws.amazon.com/free/free-tier/) to create a free account.
I think that you will need to add payment details in order to set up the account and be able to launch a server. You are able to launch the instance for free, but if you want to be able to run samples then you will need to launch a paid instance.
In the account settings you should be able to set up alerts so that you know if you will be charged for something, and the costs associated with launching the instances are clearly marked.

In addition to following the instructions that we've made below, I also recommend having a read through some of the Amazon tutorials and information pages in order to familiarise yourself with what the overall process is, as well as the terminology used.
* [Get started with AWS EC2 Linux instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)

# Initial setup for launching an instance

1. Create a security group.
2. Create a key pair. Select **"Create a new key pair"**. Give the key pair a name, select RSA and .pem if you are going to be logging in from Mac/Linux and .ppk if you will be logging in from Windows.

# Launch an AWS instance from the AMI

This section is modified from the [AWS instructions on this topic](https://aws.amazon.com/premiumsupport/knowledge-center/launch-instance-custom-ami/).

1. Open the [EC2 console](https://console.aws.amazon.com/ec2/). Amazon notes that you should select the right region for this - I have been using US East (N. Virginia), but you should choose this to be the same as your security group, selected above. Sometimes different regions may have different availability.
2. From the navigation bar, choose AMIs.
3. Find the AMI that we'll use: open the menu next to the search bar and select **Public images**. Type **ami-04ae7dc734c4934ec** into the search bar and press enter. This should bring up an AMI with the name **MicrobiomeHelper2**. 
4. Select the AMI and the choose **"Launch instance from AMI"** (orange button on the top right).
5. First, give your instance a name (this can be anything that you like). 
6. The application and OS images should already show the MicrobiomeHelper2 image.
7. Now we will choose the instance type: 
   If you want to be able to run the NCBI RefSeq Complete V205 database then I recommend the x2idn.24xlarge instance type. This has 1536 GB memory and costs ~$10 (USD) per hour (as of writing this tutorial). 
   Note that I was not able to launch this immediately after creating my account because I did not have access to enough vCPUs. My limit was increased immediately to 16 vCPUs by submitting a support request, but only to 96 after speaking with my AWS Account Solution Architect. With 16 vCPUs, you will be able to launch the x1e.4xlarge instance, which has 488 GB memory and is ~$3.33 (USD) per hour. This would allow you plenty of memory for running one of the slightly smaller databases (*e.g.* the ChocoPhlAn 3-equivalent database).  
8. Select a key pair for login. If you already made this above, then select this from the dropdown menu. If If you didn't make a key pair yet then follow those instructions now. 
9. In the network settings, under firewall, click **"Select existing security group"**. Here, you should choose the security group that you made above. If you didn't make a security group yet then follow those instructions now. 
10. Now go to Configure storage. You will need to add enough storage here that you can store the database (if you are using NCBI RefSeq Complete database then this is about 1200 GB, for the sizes of the others check the methods section of the paper) as well as your samples and the Kraken2 output files. I would add enough storage for size of database + (size of samples * 2) to ensure that you have enough space for the Kraken2 output files. 
11. You can review the details of the instance on the right hand side of the page, and then click **"Launch instance"** (orange button on bottom right of screen). 
12. Choose **View all instances** to check the status of your instance. It may take a few minutes for the instance to launch. If this didn't work then check the error message. You may need to select an instance with a lower number of vCPUs, contact AWS support to increase your available vCPUs, etc. Please get in touch if you are unsure. 
13. When the instance has launched, the status will change from "Pending" to "Running". Now you can log in to the instance.

# Logging into the instance

Assuming that you have followed the above instructions to launch an instance, now you can log into it.
This section is modified from the [Connect to your Linux instance AWS instructions](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstances.html).

1. 


