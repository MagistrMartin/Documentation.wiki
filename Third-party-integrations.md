The system uses the following third-party applications and websites:

# Lekis

Lekis is a system Lekarna Selska uses to manage stock, all the products, orders, etc. All the communication works so that Lekis imports XML files to the shared FTP/SFTP storage, and e-shop downloads and removes them and vice versa. The Lekis provides information about the whole sales history of all the products, including the sales in the physical stores and the current stock state. The e-shop exports information about all the orders to Lekis, including status updates.

# Auth0

[Auth0](https://auth0.com/) is used for registration and login of all users and is called directly from the front end via their REST API.

# Savana CZ

[Savana CZ](https://www.savana.cz/) is used for our SMTP server.

# ComGate

[Comgate](https://www.comgate.cz/) is a payment gate that handles all sorts of payments. It is called using their REST API from the backend.

# Packeta

[Packeta](https://www.packeta.com/) is a delivery service used by e-shop. The communication is done using their API from the backend. We export all the orders using particular delivery methods and automatically download all delivery updates.

# Heureka

MagistrMarek mutation is connected to the [Heureka](https://www.heureka.cz/). We export information about all the products we offer by generating an XML file. We are also scanning prices of products on other eshops as well as other eshop information partially using their API and partially by web scrapping.

# Pharmos

We are using [Pharmos](https://nshop.pharmos.cz/) to download and update product information by consuming their API and web scraping. We are also automatically adding ordered products that are not in stock to the shopping cart on their website. 

# PhramData

We are using [Pharmdata](https://pharmdata.cz/) to download and update product information by consuming their API and web scraping.

# ARES

We use [ARES](https://ares.gov.cz/) to automatically check and correct invoice information by consuming their API.

# Foxentry

We use [Foxentry](https://foxentry.com/) to validate the information entered to the forms by users. We are calling their API from our backend. 