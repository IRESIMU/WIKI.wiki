https://developers.meethue.com/

Literally I did not believe this simple command was enought 

`curl https://discovery.meethue.com/`

No idea how they pulled this off but is short of miraculous to see in action, probably the local device send data to the remote server, whit his local ip (and of course the public one), if someone else whit this same public ip does a call than the local is sent back. I love this!

```
Step 2: Create a User

Once you have the IP address of your Hue Bridge, you need to create a user (or get an existing user's credentials). Press the link button on your Hue Bridge and then run:

sh

curl -X POST -d '{"devicetype":"my_hue_app#my_device"}' http://<bridge_ip_address>/api

This will return a JSON response with a username that you will use for further API calls.
Step 3: Send Commands to the Hue Bridge
Example: Turn on a Light

Now you can use the username to send commands. For example, to turn on a light:

sh

curl -X PUT -d '{"on":true}' http://<bridge_ip_address>/api/<username>/lights/<light_id>/state

Replace <bridge_ip_address>, <username>, and <light_id> with the actual IP address of your bridge, the username you received, and the ID of the light you want to control.
Example: Change Light Color

To change the color of a light to a specific hue and saturation:

sh

curl -X PUT -d '{"hue":50000, "sat":200}' http://<bridge_ip_address>/api/<username>/lights/<light_id>/state

Example: Adjust Light Brightness

To adjust the brightness of a light:

sh

curl -X PUT -d '{"bri":150}' http://<bridge_ip_address>/api/<username>/lights/<light_id>/state

```