### [Download Win2PDF Send To Slack plug-in](https://helpdesk.win2pdf.com/index.php?/Knowledgebase/Article/View/235/0/win2pdf-send-to-slack-plug-in)

# How To Create a Win2PDF App in a Slack Workspace (one-time configuration)
If the Win2PDF Slack App is already installed, scroll down to "[How To Give Team Members Access to the Win2PDF Plug in](#how-to-give-additional-team-members-access-to-the-win2pdf-plug-in)".

1. Go to [https://api.slack.com/apps](https://api.slack.com/apps)
2. Click "Create New App"
3. Name the app "Win2PDF" and assign it to a workspace.
4. Click "OAuth & Permissions" (In the left menu).
5. Under "**Scopes -> Bot Token Scopes**" click "**Add an OAuth Scope**" and "**files:write**" 

![win2pdf slack add an OAth scope](https://user-images.githubusercontent.com/6544906/95026569-ca3f4e80-0657-11eb-991e-9d7bf2c9333b.png)

6. At the top of the page, click "**Install App to Workspace**".
7. Click Allow.
8. Copy the generated "Bot User OAuth Access Token". This is the token you need to configure the Win2PDF Send To Slack plug-in.

![Win2PDF Copy Bot User OAuth Access Token](https://user-images.githubusercontent.com/6544906/95026632-56ea0c80-0658-11eb-8d02-27c1971dde97.png)

9. Open the Slack workspace, and select the channel where you would like Win2PDF to send files.  Type “@win2pdf”, and slack will display the Win2PDF App and “not in channel”. 

![win2pdf slack add to channel](https://user-images.githubusercontent.com/6544906/95131580-e9a3ad80-0723-11eb-87c9-ddf2d2d56f79.png)

Click “Invite Them” to add the Win2PDF App to the channel.

![win2pdf slack invite to channel](https://user-images.githubusercontent.com/6544906/95131656-0e982080-0724-11eb-9a5d-2c54fc111de9.png)

10. Run "Configure Win2PDF Send To Slack" from the Windows Start Menu, and paste the “Bot User OAuth Access Token” copied in step 8 into the window and click OK. Enter the name of the channel configured in step 9 when prompted.
11. After installing and configuring the Win2PDF Send To Slack plug-in, you will see a new “Send To Slack” option in the Win2PDF File Save Window. Selecting the “Send To Slack” option will automatically upload the PDF to the Slack channel configured in step 9.

![Win2PDF File Save Window with Send To Slack option](https://user-images.githubusercontent.com/6544906/95026659-8dc02280-0658-11eb-9227-d3db5f909b86.png)

# How To Give Additional Team Members Access to the Win2PDF Plug in

1. Go to [https://api.slack.com/apps](https://api.slack.com/apps)
2. Click on the already created "Win2PDF" App.
3. Click "Install App" (In the left menu).
4. Under "OAuth Tokens for Your Team", copy the "Bot User OAuth Access Token".

![Win2PDF slack OAuth tokens for your team](https://user-images.githubusercontent.com/6544906/95131357-8580e980-0723-11eb-957a-d3305be5c3fe.png)

5. Send the "Bot User OAuth Access Token" to the team members that want to use the "Send To Slack" plug-in.
6. Instruct team members to install the Win2PDF Send To Slack plug in.
7. Have team members run "Configure Send To Slack" from the Windows Start Menu. Paste the "Bot User OAuth Access Token" into the configuration screen when prompted.

