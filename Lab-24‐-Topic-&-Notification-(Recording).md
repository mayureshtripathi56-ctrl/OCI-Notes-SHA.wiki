The Notifications service enables you to set up communication channels for publishing messages using topics  and subscriptions. The Notifications Service is used to automatically send messages, alerts and updates to users, applications or other services whenever a notification is published.

For example, an organization may want to receive an email whenever:
- CPU utilization of a server exceeds 80%.
- Cloud expenditure exceeds a defined budget threshold.
- A particular infrastructure event occurs.
- A monitoring alarm is triggered.
Topics and subscriptions work together to deliver these notifications to the appropriate destinations.

Topic is a logical communication channel used by the OCI Notifications service to broadcast messages to multiple subscribers.A topic acts as a central hub or message bus where alerts, events, or application messages are published. <html>
<body>
<!--StartFragment--><p>In simple terms, a topic represents a common channel for communicating information related to a particular purpose.</p><p>For example, an organization can create different topics for different purposes:</p><div><div>
Topic name | Purpose
-- | --
Server_Alerts | Server-related notifications
Security_Alerts | Security-related notifications
Budget_Alerts | Cloud expenditure notifications
Storage_Alerts | Storage-related notifications

</div></div><!--EndFragment-->
</body>
</html>

A Subscription defines the destination and the communication method through which a notification is received from a topic. It essentially determines who will receive the notification and how it will be delivered.
• Every topic can have zero, one, or multiple subscriptions attached to it. When a message is published to the topic, the Notification service automatically pushes that message out to all active subscriptions.
• Supported Subscription Types:
	• Email
	• SMS
	• PagerDuty
	• Slack
	• HTTPS custom URLs
	• Oracle Functions

Common Use Cases

• Event-Driven Architecture: Triggering notifications or serverless functions when a specific cloud resource changes state (e.g., a network change, an autonomous database backup completing, or an instance state altering).
• Alarms & Monitoring: Sending operational alerts from OCI Monitoring services to a DevOps team's Slack channel or email.