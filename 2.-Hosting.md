# Overview
To host our website, we used GitHub Pages. Since we created the repository before connecting it to GitHub Pages, the location of our website was originally at [dorishui.github.io/cs329e-idb](dorishui.github.io/cs329e-idb) (this website now redirects to [gamereview.me](gamereview.me)), making it a Project page. We used this [tutorial](https://www.thinkful.com/learn/a-guide-to-using-github-pages/) as a guide to connect GitHub Pages after the fact. From there, we just had to connect the domain we obtained from Namecheap to our existing repository. To accomplish this, we pointed the recently created domain to the repository. We configured the DNS to look for the GitHub Pages site ([dorishui.github.io/cs329e-idb](dorishui.github.io/cs329e-idb)) through a Canonical Name record ([CNAME](https://support.dnsimple.com/articles/cname-record/)). We created a CNAME file that contained the domain name so that the DNS knew which repository to look at. After that, we added an `index.html` file to echo “Hello World” to make sure the connection had been established.
# Domain Name
The URL [gamereview.me](gamereview.me) is provided by [Namecheap Education](https://nc.me/). Namecheap is a domain name registrar that allows for the registration, hosting, and managing of domain names. 

Namecheap allowed us to obtain a free domain through the “`.me`” top-level domain, as shown in the image below.

<a href="https://ibb.co/h4TgRF"><img src="https://preview.ibb.co/cfOFmF/namecheap.png" alt="namecheap" border="0"></a>
# Hosting Service
This project is hosted by [GitHub Pages](https://pages.github.com/). GitHub Pages allows developers to deploy websites directly from GitHub repositories without connecting to a server or a database. A description on how to setup GitHub pages can be found [here](https://pages.github.com/). GitHub Pages looks at the master branch of the repository to which it is connected, and recognizes HTML files that automatically publishes to the website. 

<a href="https://ibb.co/jEUc0a"><img src="https://preview.ibb.co/e6q6tv/Capture.png" alt="Capture" border="0"></a><br /><a target='_blank' href='https://imgbb.com/'></a>
The image above is taken from the Settings page of the repository, indicating a successful connection has been established.

Unfortunately, GitHub Pages is a static site hosting service and doesn't support server-side code such as PHP, Ruby, or Python. This is something we we will consider in future phases of the project.
