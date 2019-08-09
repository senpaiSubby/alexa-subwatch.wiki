To create the skill so that it shows up in your Alexa app and so it's recognized by your devices, head on over to Alexa skills kit development console and add a new skill by following these steps:  

This part assumes you've already setup the Docker container and have your reverse proxy setup.

**Skill Setup:**  

Go ahead and setup your developer account here. (it's free) https://developer.amazon.com/alexa/console/ask

![alt text](https://cloud.atriox.io/s/yz9D26eFfijKekp/preview "")

Click on **`Create Skill`**. On the **`Create a new skill`** page name the skill whatever you'd like and leave the rest of the options as default then click on ***Create Skill** in the top right of the screen.

![alt text](https://s.atriox.io/Xlaad "")

Leave the default **Star from scratch** on the following page and then click the last **Create Skill** button and you should be presented with the skill builder.

![alt text](https://cloud.atriox.io/s/T4DeK475eQ3MN8X/preview "")

![alt text](https://cloud.atriox.io/s/jZzPDx6WJPCDkkC/preview "")


**Interaction Model:**  

Setting up the actual skill is pretty easy. Go ahead and click on **JSON Editor** from the side bar.

![alt text](https://s.atriox.io/4XJ4B "")

Grab the file **`alexa-skill.json`** from repo and drag/drop it where it says to. You can change the **invocationName** if you want to call the skill by a different name other **Sub Watch** then click **Save Model**

![alt text](https://s.atriox.io/nCflS "")


**Backend:**  

Set the Service Endpoint Type to HTTPS, and fill in the url where you are hosting the skill at in the **Default Region** section. Whether hosting the skill via Docker or on your own server without it this will require you to setup a Reverse Proxy with a domain name to provide the Trusted SSL that Amazon requires.

![alt text](https://s.atriox.io/LCxUJ "")