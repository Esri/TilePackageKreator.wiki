Tile Package Kreator has not been automatically added to ArcGIS Enterprise of any version. The following steps describe how to add it to your ArcGIS Enterprise and they follow similar steps as described for other apps on different versions of Enterprise. For example:
- Site Scan https://support.esri.com/en/technical-article/000025292
- Survey123 https://support.esri.com/en/technical-article/000012713
- Field Maps https://support.esri.com/en/technical-article/000024488

To add Tile Package Kreator as a registered app:

1. Open the ArcGIS Portal Directory and login as a member with administrative privileges. The URL format is:
`https://webadaptorhost.domain.com/webadaptorname/sharing/rest`

2. Navigate to the administrative user’s content.
Note: The URL below must be manually typed into the address bar and cannot be accessed by clicking through the Sharing/REST web interface. In the following URL, [username] should be replaced with the aforementioned administrative user.
`http://webadaptorhost.domain.com/webadaptorname/sharing/rest/content/users/[username]`

3. Under Supported Operations choose Add Item.

4. In the Add Item form, enter:
   - Title: `qX6liWtssLPP0sif`
   - Type: `Application`
   - Type Keywords: `Application`
   - Tags: `qX6liWtssLPP0sif, Tile Package Kreator`

5. Click Add Item.

6. On the User Item page, under Supported Operations, click Share Item.

7. On the Share Item page, set Share with Everyone to True, click Share Item.

8. On the User Item page, select and copy the ID value.

9. Under Related Operations, click Register App.

10. On the Register App page, enter:
    - Item ID: This is the ID copied in step 8.
    - App Type: Select `multiple `from the drop-down.
    - Redirect URIs: This value allows the successful authentication response to be sent to the portal URL. Enter the following: `["urn:ietf:wg:oauth:2.0:oob"]`

11. Click Register App. The Registered App page displays the App ID.

12. On the Registered App page, copy the App ID value.

13. Open the ArcGIS Portal Administrator Directory and log in as a member with administrative privileges. The URL format is:
`https://webadaptorhost.domain.com/webadaptorname/portaladmin`

14. Navigate to Home > Security> OAuth> Change App ID.

15. On the Change App ID page, enter the following:
    - Current App ID: This is the App ID copied in step 12.
    - New App ID: `qX6liWtssLPP0sif`

16. Click Change App ID.