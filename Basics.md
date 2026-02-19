# Basics
## Channel
A channel is the base unit of communication in Transmitly. Out of the box, Transmitly supports Email, SMS, Push Notification, and Voice channels. You are not limited to these. Transmitly is designed for extensibility, so additional channel types (for example, physical mail, fax, or Slack) can be implemented.

## Channel Provider
Channel providers are the execution layer for channels. A provider can support one or many channels. Examples include SMTP (Email), SendGrid (Email), Infobip (Email/SMS/Voice), and Firebase (Push Notifications). Like channels, providers are designed to be extended.

## Platform Identity
A platform identity is what you may consider a user, member, or account in your system. It can contain descriptive profile data and, most importantly for communications, one or more addresses.

## Pipeline
Pipelines are where communication intent is defined. A pipeline centralizes channel configuration, provider restrictions, delivery behavior, and templated content for a domain action.
