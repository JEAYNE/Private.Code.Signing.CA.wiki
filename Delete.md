**[🏠](.) - [⭳ Download & 🔒Install](Download-and-Install) - [👀 Search](Search) - [⌫ Delete](Delete)**

# Before to delete

There are two tools to manage the certificates installed:

1. `certmgt.msc` to manage certificates at user level (current user).
2. `certlm.msc` to manage certificates at the Local Machine level.<br/>
It must be run as administrator to enable the deletion of a certificate.

# ⌫ DELETE A CERTIFICATE

Find the certificate, right click on it and select "delete".<br/>
If the "Delete" option is not present you need to run as administrator.

- If you know where the certificate is installed run `certmgt.msc` or `certlm.msc`
navigate in the left panel to the store where the certificate is installed.
Find the certificate in the right panel (Click on the header of the columns to 
change the sort order)<br/>
![delete](img/certificate_delete.png)

- If you do not know where the certificate is installed, use the **[Search](Search)** to find it,<br/>
then delete it from the search results:<br/>
![search_delete](img/certificate_search_delete.png)
