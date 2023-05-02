As well as patching Apps, DARE Update can be used to install Applications. This feature is a command line option included in the DARE Update agent, and can therefore be easily integrated into Jamf Pro policies using the included [Install or Update script](https://github.com/dare-tech/dareupdate-public/blob/main/Scripts/DARE%20Update%20-%20Install%20or%20Update.sh).

To deploy Applications via Jamf Pro, administrators typically would be required to manually package up the App installer and deploy it via a Jamf Pro policy. That App installer would quickly become outdated, meaning the administrator would regularly have to repeat this process to stay compliant.

Replacing your existing App deployment policies in Jamf Pro with DARE Update policies remediates this problem as DARE Update will always install the latest version of the App.

## Creating an App Install Policy

1. In Jamf Pro, navigate to **Computers > Policies** and click New

2. In the **General** payload, configure a suitable Display Name, Category, Trigger and Execution Frequency<br><br>
![image](https://user-images.githubusercontent.com/67438911/212750655-ff66bf20-6f34-43dc-a763-8e607abfdf83.png)

3. Navigate to the **Scripts** payload and click **Configure**

4. Locate the **DARE Update - Install or Update** script and click **Add**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212701410-ac55d24f-631e-455d-90c6-87ae10745554.png)

5. Enter the installation format identifier as the **Application Identifier** parameter value (The installation format identifier can be found in the [App catalog](https://dareupdate.co)), then enter **install** as the **Action** parameter value for a silent install, or **install-showProgress** as the **Action** parameter value for an install with an installation progress prompt (useful for Jamf Self Service installs).<br><br><img width="750" alt="image" src="https://user-images.githubusercontent.com/67438911/235694030-bc1a340b-2b00-474e-8350-cc406f03fb54.png">



6. Navigate to the **Scope** tab, configure your desired scoping target for the Application install and click **Save**<br><br>
![image](https://user-images.githubusercontent.com/67438911/212705951-16c5c155-1d7b-486c-91b4-bb8165e4ceab.png)


