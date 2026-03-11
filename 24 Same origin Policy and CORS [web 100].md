# [SOP-&-CROS] Same-Origin Policy and CORS

    - Origins and the Same-Origin Policy (SOP)
    - Cross-Origin Resource Sharing (CORS)
    - Sending Requests Between Origins


    Modern web applications often use resources and data from multiple domains or web sites. Web applications load images, fonts, and even JavaScript from external domains. When an HTML page or other resource on one domain instructs a browser to load content from another domain, the resulting request is a cross-origin request


    Browsers implement the Same-Origin Policy (SOP), a protective mechanism that limits how JavaScript code can interact with such requests and their responses. Developers can use Cross-Origin Resource Sharing (CORS) to selectively relax the SOP on their applications.

# Origins and the Same-Origin Policy (SOP)

    - Understand what an origin is in the context of web applications
    - Understand the Same-Origin Policy


    In the context of web applications, an origin is a subset of a URL. It is the combination of a protocol, a hostname, & a port number

    Let's review a sample URL and determine its origin :

        - URL: https://www.exemple.com/blog/
        - Origin:  https://www.exemple.com


    [ Explain :: Our sample URL's protocol is HTTPS. Its domain is www.example.com. The URL does not include an clear port number, so its origin uses the default port number of HTTPS [443]. Notice that the origin includes the entire domain name, including the "www" subdomain, but does not include the path value (/blog).]


    We can also use JavaScript to derive the origin of a URL:

    steps :

        - Open your web browser and then open its JavaScript Console
        - Declare a new URL object by typing u = new URL("https://www.example.com/blog")
        - Check the URL's origin by typing u.origin

        - We can also read the origin property on the global scope after loading a web page

            - self.origin
            - window.origin


    Now that we understand origins, let's review the Same-origin Policy (SOP)

    The SOP is a protective mechanism that web browsers implement to prevents resources loaded on one origin from accessing resources loaded from a different origin. A resource can be an image, HTML, data, JSON, etc

    Without the SOP, the web would be a much more dangerous place, allowing any website we visit to read our emails, check our bank balances, and view other information from our logged-in sessions

    Instead, SOP allows cross-origin requests, but blocks JavaScript from accessing the results of the request. This might seem confusing since plenty of websites have images, scripts, and other resources loaded from third-party origins.

    Let's consider an example in which https://example.com/blog uses JavaScript to access multiple resources. Some resources might be on the same domain, but on a different page. Others might be on a completely different domain

    Let's consider how same-origin policy work here:

        - https://examole.com/myInfo	Allowed	 Same Origin
        - http://examole.com/users.json	Blocked	 Different Scheme and Port
        - https://api.examole.com/info	Blocked	 Different Domain
        - https://examole.com:8443/files Blocked Different Port
        - https://bar.com/analytics.js	Blocked	 Different Domain


    All of the requests would be sent, but the JavaScript on https://example.com/blog would not be able to read the response of those marked as "Blocked"


    How do web pages embed images or other content from different domains?

    SOP enforcement depends on the type of cross-origin request, which can be divided into embeds, writes, and reads

    Use of content delivery networks (CDN), embeds might be the most common type of cross-origin interaction. Many web applications embed JavaScript files, images, fonts, and videos from CDNs or other external domains.

    It is important to note that embedding JavaScript in this way effectively bypasses the SOP. In other words, the embedded JavaScript code would be able to read the contents of the embedding page

    For example if we were to visit the https://human.com/blog directly, it could not access the contents of https://example.com/blog. However, if https://example.com/blog loads the contents of https://human.com/blog with a <script> tag, the JavaScript code would have access to the page contents

    Cross-origin writes are links, redirects, and form submissions. We can think of writes as one-way traffic. One origin can initiate a write to a different origin, but it cannot access the response

    For example, https://example.com/blog can have a form that sends a POST request to https://human.com, but SOP will block JavaScript on https://example.com/blog from accessing the response. Accessing the response would constitute a read interaction, which are all typically blocked by SOP

    While this Learning focuses on SOP and CORS, it is worth mentioning cross-site request forgery (CSRF) attacks, which exploit SOP allowing cross-origin writes. Attackers use CSRF attacks to perform actions as the victim user.

    For example, an attacker might embed a hidden form in a page that automatically submits to perform some action, such as changing a password, creating a new user, or otherwise manipulating the user's account and application access

    CSRF vulnerabilities have become less common in recent years since many frameworks include CSRF protections. Web applications can also set the SameSite attribute on cookies to indicate how browsers should handle the cookies on cross-origin requests. If a cookie has the SameSite attribute set to Lax, browsers will not send the cookie on cross-origin requests

    CSRF attacks usually require victims to have an active, authenticated session on the target site. If the browser doesn't send session cookies on the CSRF request, the attack will typically fail. Most browsers will default cookies to SameSite=Lax if no other SameSite value is set.

    Web applications can use Cross-origin Resource Sharing to enable cross-domain reads
