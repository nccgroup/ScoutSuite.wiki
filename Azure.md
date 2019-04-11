# Azure
## MFA
To run Azure with an MFA-enabled account, you must use the Azure CLI. To do this, first install the cli: https://docs.microsoft.com/en-us/cli/azure/install-azure-cli?view=azure-cli-latest  
Then, you can use `az login` to log the cli into your account. This will open a web browser and let you log in. Please note that there are no mechanism yet to login with MFA without a web browser.  
Once this is done, you can run Scout with the azure cli option `-c`:   
`./Scout.py azure -c`