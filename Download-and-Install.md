**[🏠](.) - [⭳ Download & 🔒Install](Download-and-Install) - [👀 Search](Search) - [⌫ Delete](Delete)**

# ⭳ DOWNLOAD

First, download the CA certificate **only** from a page managed by the developer.<br/>
For JEAYNE, the URL of this page is: https://github.com/JEAYNE/Private.Code.Signing.CA

On the **same page** you should also find the **thumbprint** (aka fingerprint) of the certificate.
Without this string you cannot verify the authenticity of the downloaded certificate.

A certificate is a text file using the extension `.crt` beginning with<br/>
`-----BEGIN CERTIFICATE-----`<br/>
containing many lines of 64 characters similar to this<br/>
`NpDB78URgFO3IGpJXksGhzqFXo/Rk4lzG7OEI3yTQfqGobdhjBVMuPK1kffjPvXm`<br/>
and ending with <br/>
`-----END CERTIFICATE-----`<br/>

Windows knows how to handle a `.crt` file and displays this icon before the name:<br/>
![crt_icon](img/crt_icon.png)

👉 To start you just have to double click on the `.crt` file<br/>
![crt_file](img/crt_file.png)
> Do not use right-click + _Install certificate_.<br/>
This is a shortcut that allows you to skip (important) steps.

As the file comes from the Internet you will be warned:<br/>
![crt_warning](img/crt_warning.png)

If you trust the page where you downloaded the certificate click [Open] to start the the installation.

# 🔒 INSTALL

![general](img/certificate_general.png)<br/>

If the message "**_This CA Root certificate is not trusted._**" does not appear it means 
that the certificate is already installed. You should stop by clicking [OK].

As this is a _Root Certificate_ the'_Issued to_' and '_Issued by_' fields are identical and must clearly identify the developer.<br/>
Here it is the version V1 of a private CA issued by JEAYNE for signing code produced by JEAYNE.

<hr/>

THIS STEP IS VERY IMPORTANT: Click on the '_Details_' tab.

![details](img/certificate_details.png)<br/>

Scroll down the list and select the field named **Thumbprint**.<br/>
Verify that the value displayed here is the identical to the one displayed on the download page.

The screenshot shows the thumbprint for the CA V1 used by JEAYNE.

If the thumbprints do not match, click **[OK] to stop** the installation.

If the thumbprints match, return to the '_General_' tab and click [Install Certificate...]'

<hr/>

![local_machine](img/certificate_localmachine.png)

For a CA it is strongly recommended that you install this certificate at the machine level,
i.e. for all users (present and future), and not just for the current user.<br/>
Therefore select '**_Local Machine_**'.

After clicking the [Next] button you will have to enter the administrator credentials.

<hr/>

![store](img/certificate_store.png)

1. Select "_Place all certificates in the following store_"
2. Click on [Browse...] to select the store.
3. In the new window select "_Trusted Root Certification Authorities_"
4. Click [OK]
5. Click [Next]

<hr/>

This window is a summary of the previous step:

![completing](img/certificate_completing.png)<br/>

Click [Finish]

<hr/>

Read this Security Warning carefully. Windows is giving you one last chance to 
stop the installation. It is showing you the name of the CA and the Thumbprint
of its certificate.

![thumbprint](img/certificate_thumbprint.png)

Note: If you do not get this security warning it means that this certificate is already installed.

Once again, if the Thumbprints match you can click on [Yes].

<hr/>

![successful](img/import_successful.png)<br/>

Click [OK]

Click [OK] to close the first window, the one opened by the double-click.

# 🔍 VERIFY

Double click again on the `.crt` file.

Windows now displays the purposes of this certificate:<br/>
![verify](img/certificate_verify.png)

If you get a message starting with "_This CA Root certificate is not trusted._" 
this means the certificate is not installed.

Click on the 'Certification Path' tab:

![ok](img/certificate_ok.png)

The status displayed at the bottom should be "**This certificate is Ok.**"

Click [OK] to close


Et voilà!

_Note: This task must be performed on every machine on which you are deploying code signed by this CA._
