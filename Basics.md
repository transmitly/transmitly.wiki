# Channel
A channel is the base of all communications. Out of the box, Transmitly supports: Email, Sms and Push Notifications. That doesn't mean you're limited by these channels. Transmitly is built with extensibility in mind at all times. This means that if you have a need for any kind of channel, say, physical mail, fax, Slack, practically any kind of channel can be built in.

# Channel Provider
Channel Providers are the work horses for your Channels. A Channel provider can provide support for one to many channels. An example of a channel provider would be: SMTP (Email), SendGrid (Email), Infobip (Email & SMS) or Firebase (iOS/Android/App push notifications). Just like channels, channel providers ready to extend the Transmitly framework.

# Platform Identity
A platform identity is what you might consider a User or Account in your current system. A platform identity can contain all the information to describe the details of the identity (name, age, phone etc). More importantly, when speaking about communications, an platform identity also contains one to many addresses. 

# Pipeline 
Pipelines are where the real power of Transmitly starts to materialize. With a pipeline you gain the control of managing communications in a single location. You can also manage which communications are available and which channel providers are allowed to send them. We also have some more exciting uses in the works. Stay tuned!