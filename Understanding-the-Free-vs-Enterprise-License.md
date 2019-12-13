Listman.io is a **commercial software** but purposely designed to be run in a free mode for better learning and evaluation experience. There is **no trial** so you have unlimited time to make sure Listman.io fits all your organization archiving or exporting needs. 

We recommend you to start run Listman.io using a Free License and first learn how to archive/export data from your Development or Staging SharePoint servers. Once confident with app configuration you could easily [subscribe to the Enterprise License]() and make the most from your archiving or exporting procedures.

> Free License is limited to archive or export only 50 records from one SharePoint Instance per run. You could have just one Free License for your account. If you want to archive or export more than 50 records monthly we recommend you to upgrade to Enterprise License. Enterprise License also includes priority support.

Look at the table below to choose between Free or Enterprise Licenses.

| Listman.io Feature  | Free License | Enterprise License |
| ------------- | ------------- | -----------------|
| Unlimited sites |  ✅ |  ✅ |
| Unlimited lists |  ✅ |  ✅ |
| Unlimited jobs |  ✅ |  ✅ |
| Support large lists archiving/exporting (over 5000 threshold)   |  ✅ |  ✅ |
| Delete list items after archiving/export |  ✅ |  ✅ |
| Download list attachments |  ✅ |  ✅ |
| Run as CLI |  ✅ |  ✅ |
| Run as Windows Service |  ✅ |  ✅ |
| Cron Scheduler |  ✅ |  ✅ |
| Email Support |  ✅ |  ✅ |
| Priority Support |  ❌ |  ✅ |
| Records/documents archiving/export per run |  50 |  ♾️, No Limit |
| Cost |  Free |  $69 / per month / per SharePoint Instance |

### Note on Sharepoint Instance
So what is SharePoint Instance? Let's assume that your root SharePoint site is accessible by the URL address (also known as `siteUrl`): 

```sh
https://listman.sharepoint.com/
```

We will call that unique installation of SharePoint Server as **SharePoint Instance**. Your SharePoint Instance could have multiple sites and lists. So one Enterprise License lets you to archive or export data from any site/list on one SharePoint Instance.

### Get Your Free License Details

To run the Listman.io application for the first time you have to know your *license* details. We define **license** as a set of:

* SignIn email (like `peter.pan@gmail.com`)
* SharePoint host (like `demo`, `listman.sharepoint.com` or `localhost`)
* AppKey (like `listman-*****-io`)

To get your Free License details:
1. Go to [www.listman.io](https://www.listman.io)
2. Sign In with your Microsoft Account email. After Sign In you'll redirected to your [Dashboard](https://www.listman.io/dashboard). 

![image](https://user-images.githubusercontent.com/13550565/70402399-2fdda100-1a6e-11ea-8356-60f742cb3e6c.png)

3. Note your Microsoft Account email on the top of the page near your name. You'll need it on the configuration step later.

<img style="display: block; margin: 0 auto;" src="https://user-images.githubusercontent.com/13550565/70385182-cb1b3b80-19c6-11ea-87f4-549562458d8a.png" alt="drawing" width="300"/>

4. Go to "Licenses" section and note the following details for the `demo` license:
 * Host name: `demo`
 * AppKey: `listman-*****-io`

![image](https://user-images.githubusercontent.com/13550565/70397377-ad90b500-1a4c-11ea-9d55-40d091bc19dd.png)

Now we ready to create your first SharePoint Application (also known as Application Context or App-Only) that will be used to authorize Listman.io app against your Sharepoint Instance. 

### How to Subscribe to Enterprise License

If you are a new user of Listman.io you could skip this section and circle back to it later after trying Listman.io app by using a Free License.

If you want to run archiving procedure on a full scale **without 50 records per run limitation** you have to subscribe to an Enterprise License:
1. Go to [www.listman.io](https://www.listman.io)
2. Sign In with your Microsoft Account email. After Sign In you'll redirected to your [Dashboard](https://www.listman.io/dashboard). Note your Microsoft Account email. You'll need it on the configuration step.
<img style="display: block; margin: 0 auto;" src="https://user-images.githubusercontent.com/13550565/70385182-cb1b3b80-19c6-11ea-87f4-549562458d8a.png" alt="drawing" width="300"/>
3. Go to Billing details section and add details of your credit or debit card. 
4.  Make sure there is no errors and click **Update** twice. Once your billing details is saved you'll see a green label `Provided`.

![image](https://user-images.githubusercontent.com/13550565/70397403-d749dc00-1a4c-11ea-9d03-8e3076d19a21.png)


5. You could always change your billing details in the future. Just type a new card details and click on **Update** twice.
> **Note:** we never store your billing detail on our servers. All the billing information and payments processed by Stripe. 
3. Once billing details are added, go to Licenses section
4. Click on **Add license** button near `licenses` section (big plus icon)

<img style="display: block; margin: 0 auto;" src="https://user-images.githubusercontent.com/13550565/70407048-c9607f00-1a7d-11ea-8912-b8aba0c5228e.png" alt="drawing" width="200"/>

5. Type name of the new SharePoint `host` you want to archive or export data from like `listman.sharepoint.com` or `localhost`. If you host is accessible only by IP address or localhost type them as they are. **Do not type port**. 

![image](https://user-images.githubusercontent.com/13550565/70407093-f745c380-1a7d-11ea-82c9-97ce333366bd.png)


7. Check your license details, note generated `AppKey` and click on **Activate** button **twice** to confirm activation.

![image](https://user-images.githubusercontent.com/13550565/70397587-89ce6e80-1a4e-11ea-90c9-e86c6d2a34f6.png)

> **Note**: you can't change the **Host** after your license is activated so make sure to thoroughly check your details.
8. You could **Unsubscribe** from active license at any time. For that click on **Unsubscribe** button **twice**. Once unsubscribe your licence will be deactivated immediately and any archiving or export run will fail on license validation step. 

![image](https://user-images.githubusercontent.com/13550565/70397601-a9659700-1a4e-11ea-94e9-c7bee237fdc5.png)

> **Note**: Listman.io doesn't support *Pausing* for a license.

9. If you need to archive or export lists from multiple SharePoint Instances available on different **hosts** you have to create a new license for each host.

> Once license is activated your card will be billed immediately. Make sure you have sufficient funds available on your card each month so your subscription will stay active.

### **`siteUrl` vs `host`** 
Your SharePoint Instance is usually available via urls like:
 * `https://listman.sharepoint.com`, 
 * `https://localhost:4545` or even 
 * `https://192.123.23.12`. 
 
 That url is also known as `siteUrl` and used by Listman.io to establish connection with SharePoint Instance (using CSOM). We define `host` for `siteUrl`s as 
 * `listman.sharepoint.com`, or
 * `localhost`, or
 * `192.123.23.12` (note the absence of a port number). 
 
 When Listman.io app is running we match the `siteUrl` with the `host` from the license details provided in the config file and throwing an error if there is any difference.
 
 > **Note**: `demo` is a special type of host used for the Free License so the Listman.io app could be run in demo mode for any `siteUrl` but with **50 records per run limitation**.