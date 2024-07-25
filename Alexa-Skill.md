https://www.home-assistant.io/integrations/alexa.intent/

https://github.com/IRESIMU/WIKI/tree/main/Alexa

# Makes sense to exists
* Do we have green energy excess ? (So I can decide to maybe turn on heating more etc)

# Can be interesting to know but fundamentally useless
* Which devices are absorbing the most ?
(In theory if you get the consumption of the fridge for a day you can understand if is working fine or need to be replaced / fixed, but this is not really doable without many more info of the model, usage etc)

* How charged is the battery in the house ?

* How much until battery is fully charged ?

# Those can be done, but 99.999% are obvious choices so there is no really a reason not to do in auto
* If energy is cheap charge the car, and related variation.

```JSON
                {
                    "name": "batteryChecker",
                    "slots": [],
                    "samples": [
                        "what is the battery charge level",
                        "tell me the battery level"
                    ]
                },
                {
                    "name": "greenEnergy",
                    "slots": [],
                    "samples": [
                        "do we have green energy",
                        "do we have excess energy",
                        "is energy cheap now",
                        "if energy is cheap now"
                    ]
                }
```
