There is a common scenario in Feed Henry, where an application hosted on the platform requires connectivity to an external service. When this occurs the ability to communicate with that external service is monitored by our operations team, but there is no way for us to share that information with the developers actually using and relying on that connection.

This is where the Health Monitor is useful. After installing this application as a service in the Studio, it can be configured to check connectivity to any host on any port, via TCP or via HTTP GET or HTTP POST. This allows the developers using the studio to analyze their connectivity when developing applications or debugging issues with their applications.

To get started you will first want to [[install|Installation]] the app.