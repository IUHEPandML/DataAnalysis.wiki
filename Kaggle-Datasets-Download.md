# **How can download any data from Kaggle website from command line in terminal?**

 ### Note : If you haven't downloaded Kaggle CLI before, start from step 4 first after doing that go back to step 1

**1.**  Requires a Kaggle account, if you do not have an account, you can create a new account from this link -> https://www.kaggle.com/#

**2.**  After entering your profile, go to the 'account' tab in the sorted options and create a new API Token, below is the image to help:
<img width="1012" alt="Ekran Resmi 2023-03-06 11 15 0055" src="https://user-images.githubusercontent.com/93939758/223054471-33b0f48e-d2e0-49be-9a01-0109574fe062.png">

**3.**  After doing this, a file called **kaggle.json** with the username and user key is downloaded. Copy this file to the directory where you want to download your dataset. 
* Go to Kaggle and copy the API link of the dataset you want to download, below is the image to help:
<img width="479" alt="Ekran Resmi 2023-03-06 11 01 0017" src="https://user-images.githubusercontent.com/93939758/223051744-bbf7267d-7e24-4a55-a523-acf601f104fe.png">

**4.**  Now copy this link to terminal. After doing this, the dataset will start downloading. In order to use the 'kaggle' command required for this process, the following settings must be made before starting the download:

       1. Run this line in terminal by typing ' pip install kaggle '

# If you ran it correctly, you should have downloaded the package that will enable you to use the kaggle command.

* _`In summary, using the kaggle command, we created the API Token from the kaggle website and obtained a kaggle.json file and moved this file to the directory where we want to download the dataset. Then we were able to download the dataset by copying the API link of the dataset to the terminal. In order not to mess things up, you can create a new file with the mkdir command and perform the operations here.`_