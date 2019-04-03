When you're ready to set up Einstein Bots for your production org, you need:

* A Service Cloud license
* A Live Agent license
* Lightning Experience
Publish a Salesforce Community
Next, let’s turn on communities so that Ursa Major Solar can give customers an easy way to interact with them. Once you enable Communities, you can’t turn it off.

* From Setup, enter Communities Settings in the Quick Find box, then select Communities Settings.
* Select Enable Communities.
* Enter a unique domain name and click Check Availability.

 Note
 Keep in mind that you can’t change your Lightning Platform domain name after you enable your community. To minimize confusion, companies usually use their company name as the domain. Make sure to coordinate with your marketing team and executives to set up a unique name for your business. If you set up more than one community, you can append the community name to the URL to differentiate between them.

* Click Save.
* Click OK.
* Your browser settings may require you to click Open to open in a new browser.
* You should have been redirected to the All Communities page in Setup, but if not, enter All Communities in the Quick Find box, then select All Communities.

* Click New Community.
* Select the Customer Service template.
* Click Get Started.
* Name the community Ursa Major Solar.
* Click Create.
* It’s that easy—you now have a community! Time to adjust the security settings to allow the live web chat feature.

* Click the Builder tile. If the popup box appears, click X to close it.
* Click the Settings icon Settings icon in the upper left.
* Click Security.
* Change the default Content Security Policy (CSP) from Strict CSP: Block Inline Scripts and Script Access to All Third-party Hosts (Recommended) to Allow Inline Scripts and Script Access to White listed Third-party Hosts.
* Click Allow in the popup window.
* In the Trusted Sites for Scripts below the CSP section, click + Add Trusted Site.
* For the Name, enter LiveAgent.
* For the URL, enter https://d.la2-c1-ph2.salesforceliveagent.com.
* Make sure Active is checked.
* Click Add Site.


Run the Live Agent Guided Setup Flow

The Live Agent setup flow is a fast and easy way to get up and running with live web chat. When you complete the flow, you’re ready to start chatting with your Ursa Major Solar customers.

* Click Bot setup icon in the top left.
* Select Salesforce Setup.
* You should be returned to the All Communities page in the Service Setup. If not, enter Communities Settings in the Quick Find box, then select Communities Settings.
* Copy the URL associated to the Ursa Major Solar community.
* Click the Home tab to go to Service Setup Home.
* Click View All and then search for and select Live Agent Setup.
* Click Start.
* For Queue Name, enterFAQs.
* For Name This Agent Group, enter Ursa Major Solar Chat Agents.
* Click the plus sign next to your name.
* Click Next, then Next.
* For Website URL, paste the URL you just copied.
* Salesforce Site Domain: Ursa Major Solar.
* Click Next.
* Click the Service tile then Next.
* Click Next.
* You do not need to copy and paste the code since your Trailhead Playground already has the Snap-ins Chat available. Snap-ins Chat uses Live Agent, but with a simpler setup, to power chats with your customers on your communities or websites. Click Next.
* Click Finish.
