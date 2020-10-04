# Configuring the Win2PDF Send To Slack plug-in

1. Go to [https://api.slack.com/apps](https://api.slack.com/apps)
2. Click "Create New App"
3. Name the app "Win2PDF" and assign it to a workspace
4. Click "OAuth & Permissions" (In the left menu)
5. Under "Scopes -> Bot Token Scopes" click "Add an OAuth Scope" and "files:write" 

6. At the top of the page, click "Install App to Workspace".
7. Click Allow.
8. Copy the generated "Bot User OAuth Access Token". This is the token you need to configure the Win2PDF Send To Slack plug-in.
9. Open the Slack workspace, and select the channel where you would like Win2PDF to send files.  Type “@win2pdf”, and slack will display the Win2PDF App and “not in channel”. Click “Invite Them” to add the Win2PDF App to the channel.
10. Run "Configure Win2PDF Send To Slack" from the Windows Start Menu, and paste the “Bot User OAuth Access Token” copied in step 8 into the window and click OK. Enter the name of the channel configured in step 9 when prompted.
11. After installing and configuring the Win2PDF Send To Slack plug-in, you will see a new “Send To Slack” option in the Win2PDF File Save Window. Selecting the “Send To Slack” option will automatically upload the PDF to the Slack channel configured in step 9.
