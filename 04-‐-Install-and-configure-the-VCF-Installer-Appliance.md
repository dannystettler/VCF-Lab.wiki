# Install

Deploy the OVA from the depot path /PROD/COMP/SDDC_MANAGER_VCF
Use THIN as diskmode and make sure the DNS and NTP Setting are correct and the hostname can be DNS resolved in both ways.

Once the appliance has been deployed a modification needs to be done to enable the use of an HTTP-Only Offline Depot.

SSH into the appliance with:  ``` ssh vcf@<vcf-installer-ip>  ``` and switch to root with ``` su - ```

then
```
echo "lcm.depot.adapter.httpsEnabled=false" >> /opt/vmware/vcf/lcm/lcm-app/conf/application-prod.properties
systemctl restart lcm
```


# Monitoring a Deployment
The deployment of a VCF Environment is a multi-hour procedure with a lot of activities under the hood. To monitor the deployment the logfile is available in the VCF Installer appliance (and later in the process also on the SDDC Manager applicance). 

SSH into the appliance with ```ssh vcf@<vcf_installer-appliance> ```and run

``` tail -f /var/log/vmware/vcf/domainmanager/domainmanager.log ```

Please be aware that even if the UI part of the deployment is displayed in the VCF Installer appliance, the deployment tasks and the deployment logfiles will be handed over to the SDDC Appliance once the SDDC Manager is operational. After the handover the deployment log file of the SDDC Manager needs to be consulted (same name and location, but different appliance)

<img width="1470" height="363" alt="image" src="https://github.com/user-attachments/assets/0ad0d38e-8ae0-476f-a7b1-f5ac0b9ce46b" />


