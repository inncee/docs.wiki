This guide will help walk you through installing the Inncee application for your Shopify Store.

## 1. Installing the Inncee app in Shopify
The Inncee app allows us to connect to your store's system, allowing us to be automatically notified when you make update your store catalog or receive orders.

> At the moment, our Inncee app is under review by the Shopify app store as we comply with their billing requirements. So you won't be able to find our app in the Shopify app store right now. Currently this is the only method for installing Inncee in your store.

### 1.1 Create your Inncee account

Create your Inncee account at <https://beta.inncee.com/auth/register>. Be sure to select "Shopify" as your platform in step 2 of the registration process.

![](https://beta.inncee.com/images/screenshots/registration-step-1.png)

### 1.2 Enter your myshopify domain to begin installing the app

In step 3 of the registration process, you'll be prompted to enter your store's myshopify domain. Once you've filled in your domain, click on the "Begin installation" button and you'll be directed back to your Shopify store where you'll need to approve our app install request.

![](https://beta.inncee.com/images/screenshots/registration-step-3.png)

### 1.3 Approve the permissions Inncee is requesting on your Shopify store

Login to your Shopify store and you'll be navigated to a page in your store that shows our app requesting for a few READ permissions. You'll need to approve our permission request in order to continue.

### 1.4 Install your Inncee tracking script in your theme files

Once you've finished approving the permissions, you'll be redirected back to your Inncee dashboard and there will be just 1 final step to complete the installation. 

Embedding your tracking script in your Shopify theme files.

![](https://beta.inncee.com/images/screenshots/registration-script-install.png)

```html
<script type="text/javascript"
src="https://api.inncee.com/scripts/shopify/tracker/YOUR_ACCOUNT_ID"></script>
```




