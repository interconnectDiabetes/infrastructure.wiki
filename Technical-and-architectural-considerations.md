In the same way that there can be a large variation in personnel, there can be a large difference in the hardware set ups available. Examples of things to consider:

operating system - linux or Windows
Is Docker supported? Not using Docker makes it more challenging to have a working set up, and it can be harder to upgrade the R components.
Generic VM infrastructure where there is more freedom, or if the server has to remain within the secure environment?
Networking - will they open the firewall to all or only a specific range? This will influence if you need a central analysis server or not.
Do they have the ability to assign a fully qualified domain name to their server and obtain an SSL certificate? This can be challenging for some institutions which means they end up using a self signed certificate (this is possibly OK if the firewall is not open to all).
Authentication - lots of options. 2FA. Centralised and so on
Central analysis server. pros and cons.
Staging and production? or just production
