# Santo Subito
https://medium.com/swlh/get-started-with-amazon-alexa-skills-proactive-events-api-5b082bcb282c

# Dal Supporto
Hello there,

Thanks for reaching out to us!

I understand you would like to trigger a push notification and make Alexa announce it using your skill. I will be happy to provide some clarification about that.

I kindly need to inform you that this functionality is not supported at the moment. Interactions with an Echo device must begin with a user verbally or physically interacting with the device in question.

However, it is possible to programmatically send a "Messaging.MessageReceived" request to your skill's back-end using the Skill Messaging API, but even so, you still cannot use this API to “wake” a particular device and make Alexa announce something.

Alternatively, you can make use of proactive events to send timely updates and notifications to your devices. This allows you to keep your users informed with real-time information and enhances the overall user experience.

You can find further information in our Developer Documentation through the links mentioned below:

https://developer.amazon.com/en-US/docs/alexa/smapi/proactive-events-api.html

https://developer.amazon.com/en-US/docs/alexa/smapi/schemas-for-proactive-events.html