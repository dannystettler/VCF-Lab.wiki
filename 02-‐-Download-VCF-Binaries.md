The easiest way to download all the files and create the structure for an offline depot its to use the powershell script written by William Lam. I've modified it to be able to configure the release to be downloaded. See the first few lines of the script. 

<img width="1120" height="562" alt="image" src="https://github.com/user-attachments/assets/340a3b6c-fe40-42cb-af0c-5081ce73ce57" />
<img width="1120" height="562" alt="image" src="https://github.com/user-attachments/assets/340a3b6c-fe40-42cb-af0c-5081ce73ce57" />


Script: https://github.com/dannystettler/VCF-Lab/blob/main/setup_vcf9x_offline_depot.ps1

To run the script you have to be on the Broadcom VPN and have Powershell installed. On Mac install Powershell with Homebrew and start it with pwsh 

After downloaded transfer the complete folder structure to the prepared webserver the direectory PROD needs to be the first layer under the document root.

