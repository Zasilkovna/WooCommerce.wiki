We are glad you have decided to learn more about our free plugin, developed and maintained directly by Packeta. Undoubtedly, you would like to know which features our plugin provides. In the following text, you will find chapters containing not only the overview of functions our plugin provides but also a guide on how to set up and use the plugin. Let’s get into it then. 

# Features

### Installation of our plugin allows you to: 

* Deliver to pickup places of Packeta Doručení na výdejní místa Zásilkovny (Czech Republic, Slovakian Republic, Hungary, and Romania). 
* Deliver to pickup places of carriers all around Europe 
* Automatically send orders to Packeta with one click. 
* See the tracking number with a link to a website with the shipment tracking for each order sent to Packeta. 
* Print labels, including direct carrier labels. 
* Set up an 18+ age verification setting for every one of your products. During the packet delivery, the age of the end customer will be verified.  
* Print shipment lists (AWB). 
* Change the destination pickup point of an existing order in the WordPress administration. 

### Your customers will see two changes in your e-shop: 

* An option to choose a pickup place in the e-shop checkout using the widget v6. 
* Widget HD – a tool, that allows the customers to verify their delivery address before finishing their order. You can choose whether this verification should be required, optional or disabled.  

# Plugin installation

We have prepared for you a brief guide, in which we will show you the basic setup needed before you start working with the Packeta plugin. 

If you have not installed any older versions of our plugin yet, move over to the administration of your e-shop. You can then install the plugin in the **Plugins** section.  

Click on the **Plugins** section, and in the following selection, choose the **Add new** option. In the **Add new** subsection, find the Packeta plugin by filling in **Packeta** into the search bar in the top right. Find the **Packeta** plugin and click on **Install** and then on **Activate**.

![0 1 install](https://user-images.githubusercontent.com/92293068/161494200-384939ad-bf3c-4694-8258-8988de1a56d9.png)

![0 2 activate](https://user-images.githubusercontent.com/92293068/161494301-55af3f21-4ec1-4728-92a3-a121b186b417.png)

After a successful installation of the plugin, you will see a new section named **Packeta** appear in your WooCommerce administration. This section contains the options for setting up the plugin.

# Settings

Before you start using the plugin, you will have to set up the following:   
1. Shipping zones in WooCommerce 
2. Set up the Products section 
3. General settings of the Packeta plugin 
4. Run an update of carriers and then set them up 

## Setting up of shipping zones in WooCommerce 

The setup of our plugin also requires the setup of shipping zones in the **WooCommerce** section. The **Shipping** tab and **Shiping zones** category is where you will be able to set up all the settings important to our plugin. 

* This tab contains a list of all the shipping zones, that can have a shipping method assigned to them. This shipping method will then be offered in the shipping zone it has been assigned to.  
* If you would like to use the Packeta shipping method in your shipping zone, you will have to activate this shipping method first. 

Choose a shipping zone and click on **Edit** shown under it. 

![2 WC - shipping zones](https://user-images.githubusercontent.com/92293068/161502808-d3877078-e96b-4b87-be6a-267a097fff85.png)

Click on the **Add shipping method** button, choose **Packeta** and then click on **Add shipping method** in the modal menu.  

This method should now be shown in the **Shipping methods** part and be enabled by default. This setting will also automatically save. 

If it is not enabled, click on the **Enabled** switch next to **Packeta** shipping. It will be necessary to save the change by clicking **Save changes** afterward.  

![3 shipping methods](https://user-images.githubusercontent.com/92293068/161503347-f507669b-dc32-41a4-bb08-62b81de5c977.png)

Repeat this process for all the shipping zones, for which you would like to enable the **Packeta** shipping method.

## Setting up of the Products section 

Our plugin adds the option to check an **Age verification 18+** option for each product in the **Packeta** tab. In case an order would contain a product with this option checked, the end customer will be required to verify his age during the parcel pick up. 

You can find this feature in the **Products** section, in the subsection **All products**. Under the chosen product, click on the **Edit** button. On the following page, you can find the **Product data**, where you can find the **Packeta** tab. In there you will find the above-mentioned **Age verification 18+ option**.

![4 age verification](https://user-images.githubusercontent.com/92293068/161503656-5648b1fb-cab4-4e8a-8a65-e874fc1071c5.png)

The plugin can also calculate the overall weight of an order, from the weights of individual products in it, if they have filled out the weight in the **Shipping** tab.   

**If you do not have the weight set up for all of your products, we recommend doing so.**

In case the products in the order do not have the weight set up, it will be necessary to fill the weight of the order manually in the order edit. You can find more information about the order edit in the **Working with the plugin** chapter.  

![5 weight setting](https://user-images.githubusercontent.com/92293068/161503954-5c2d946c-9c89-425f-814c-f06d48ba8d79.png)
 
## General set up of the Packeta plugin 

Now it will be necessary to configure the basic plugin settings in the **Packeta** section, subsection **Settings**. 

![6 packeta settings](https://user-images.githubusercontent.com/92293068/161504083-22810d3c-47dc-40ce-bd91-f7696b23d22f.png)

### API password

Here you can fill out the API password of your Packeta client account. You can find this password in the [User support](https://client.packeta.com/support/) subsection.

![7 API password](https://user-images.githubusercontent.com/92293068/161504282-3551b384-ecb3-4e06-b130-64b701d6d3af.png)

### Sender

This parameter requires a specific **Sender** created in your client section, that will be used for the submission of packets to our system. In this field, you have to fill in the sender **indication**, which can be found in your **client section**, in the **User information** subsection, in the [Sender](https://client.packeta.com/senders/) tab. 

![8 user indication](https://user-images.githubusercontent.com/92293068/161504530-89638926-ea76-474e-95bb-0cbb1ad9ac12.png)

### Packeta Label Format

Now you will have to choose a format of the labels for delivery to Packeta’s own pickup points and for the labels that will be created if direct courier label creation is unavailable.  

NOTE: The formats marked as “on a page of same size” are used for generating individual labels for use in label printers. 

### Carrier Label Format

Here you can choose the format of labels, for when the direct carrier label generation will be possible.  

### Payment method that represents cash on delivery 

Here you can choose the payment method that will be considered as cash on delivery payment by our plugin. Any order with this payment method selected will be submitted to our system with a cash on delivery equal to the overall value of the order. 

The “--” option is used for disabling the option of having a cash on delivery payment method. With this option selected, no order submitted to Packeta will be paid with cash on delivery. 

### Packaging weight

This parameter is used for declaring the average weight of packaging materials of the physical packet. This weight will be added to the weight of the products in the order during the automated calculation of order weight. This weight will be added only if there is at least one product with weight set up in the order.  

**Click on the Save Changes button.**

## Run update of carriers 

Before we move over to the set up of individual carriers, it is necessary to update the list of available carriers. In the **Packeta-Carrier** settings section, click on the **Run update of carriers** button. After the update, the list below will be filled with all the countries you can deliver to with Packeta.  

NOTE: There are countries in the list that require customs declarations for any parcel being delivered to them. Our plugin is unable to work with carriers in these countries as of now, so you will be unable to set them up or activate them. All such carriers will have an error message with a blue stripe next to them “Cannot use this carrier because requires customs declaration”.  

![9 carriers update](https://user-images.githubusercontent.com/92293068/161505016-5b2d6aee-4cff-47b4-882a-aa5786461ace.png)

## Carrier settings 

Now it is necessary to set up shipping for each country that you want to deliver to. The **Packeta-Countries** section contains a list of all the countries you can ship to with Packeta. Next to the country, you would like to set up is a button **Set up**.  

![10carriers set up](https://user-images.githubusercontent.com/92293068/161505153-cb74d2d6-aa69-405b-b3ca-84971248a0c9.png)

**ATTENTION!** Set up the carriers one by one. First, it is necessary to check the **Active carrier** field if you want to use the carrier. Then after setting up the carrier, don’t forget to click on **Save changes**. Otherwise, you will lose all the data you filled in. Do not forget to set up carriers one by one and always save after setting up the carrier.  

### Active carrier 

Check this field if you want to activate this carrier. 

### Display name  

Here, you can fill in the name under which the carrier will be shown in your e-shop, during the shipping selection. <span style="color:red">Required!</span>. 