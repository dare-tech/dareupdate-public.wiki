# Introduction

When deploying DARE Update via your MDM, it is important to do so in the order outlined in these wikis. The configuration profiles must be in place prior to pushing out the installer PKG and launch daemon scripts to ensure that DARE Update has the required information by the time it is installed and running across your estate.

# Clone the DARE Update repository locally

All resources required for these setup steps are included in the Github repository, so before you get started ensure you have cloned the repository locally.

**Cloning the Github repository**

1. Navigate to the [Github repository](https://github.com/dare-tech/dareupdate-public)

2. Click the **<> Code** dropdown and choose your preferred method to clone the repository. If you are unfamiliar with Github, choose the **Download ZIP** option to download the resources in .ZIP format<br>![image](https://user-images.githubusercontent.com/67438911/211322313-23ce6dd5-6570-40eb-834e-301fd0954836.png)


# Create DARE Update Categories

To ensure that all DARE Update configuration is organised and grouped together in your Jamf Pro environment, you first of all need to create a category for DARE Update. You will also need to create an Application Updates category for the Self Service policy to reside in.

**Creating the DARE Update categories**

1. In Jamf Pro, navigate to **Settings > Global > Categories** and click **New**

2. Enter "DARE Update" as the category name and click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211056036-96a9d547-93af-44fd-b864-41ee3d392d50.png)

3. Click **Clone** on the newly created DARE Update category<br><br>
![image](https://user-images.githubusercontent.com/67438911/212377090-b84f9e26-b2f8-4d42-9b59-915f1c63598e.png)

4. Replace the **DARE Update copy** text with **Application Updates** and click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212377308-e2fcdd70-5772-4978-b2c7-30066606a1b1.png)

***

**Next Step: [Upload Configuration Profiles](https://github.com/dare-tech/dareupdate-public/wiki/Configuration-Profiles)**



