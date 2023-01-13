# Introduction

When deploying DARE Update via your MDM, it is important to do so in the order outlined in these wikis. The configuration profiles must be in place prior to pushing out the installer PKG and launch daemon scripts to ensure that DARE Update has the required information by the time it starts to run on your computers.

# Clone the DARE Update repository locally

All resources required for these setup steps are included in the Github repository, so before you get started ensure you have cloned the repository locally.

**Cloning the Github repository**

1. Navigate to the [Github repository](https://github.com/dare-tech/dareupdate-public)

2. Click the **<> Code** dropdown and choose your preferred method to clone the repository. If you are unfamiliar with Github, choose the **Download ZIP** option to download the resources in .ZIP format<br>![image](https://user-images.githubusercontent.com/67438911/211322313-23ce6dd5-6570-40eb-834e-301fd0954836.png)


# Create a DARE Update Category

To ensure that all DARE Update configuration is organised and grouped together in your Jamf Pro environment, you first of all need to create a category for DARE Update.

**Creating the DARE Update category**

1. In Jamf Pro, navigate to **Settings > Global > Categories** and click **New**

2. Enter "DARE Update" as the category name and click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/211056036-96a9d547-93af-44fd-b864-41ee3d392d50.png)

***

**Next Step: [Upload Configuration Profiles](https://github.com/dare-tech/dareupdate-public/wiki/Configuration-Profiles)**



