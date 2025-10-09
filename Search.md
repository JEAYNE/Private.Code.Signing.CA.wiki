**[🏠](.) - [⭳ Download & 🔒Install](Download-and-Install) - [👀 Search](Search) - [⌫ Delete](Delete)**

# Before to search

There are two tools to manage the certificates installed:

1. `certmgt.msc` to manage certificates at user level (current user).
2. `certlm.msc` to manage certificates at the Local Machine level.

# 👀 SEARCH A CERTIFICATE

Press [ ⊞ + R] and enter `certmgt.msc` or `certlm.msc`
depending where you want to search.

![run](img/search_run.png)

Click [OK] to run the program.

<hr/>

In the left panel, right click on the first item at the top of the list.

![find](img/search_find.png)

In the menu select "Find Certificate..."

<hr/>

In the field '_Contains_' enter a string (case-insensitive) that can help you
to find the certificate.<br/>
For example enter JEAYNE.

Then click [Find Now].

![result](img/search_result.png)

You can use the '_Find in_' field to restrict the search to a type of certificates.<br/>
For example, the JEAYNE CA certificate is in the "_Trusted Root Certification Authorities_" group.

You can also use the '_Look in Field_' to defined where to search the string in the certificates.<br/>
For example, if you look for "801149" in the field '_SHA1 hash_' there is a high probability of finding
the JEAYNE CA V1 certificate.

Note: the '_SHA1 hash_' is the thumbprint.
