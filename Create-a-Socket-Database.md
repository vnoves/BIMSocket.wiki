You can create a Database yourself manually or you can user our custom express creator.

**Create Firebase Database manually**
=======================================================================================

1. If you haven't already, create a Firebase project: In the [Firebase console](https://console.firebase.google.com/), click Add project, then follow the on-screen instructions to create a Firebase project or to add Firebase services to an existing GCP project.

2. Navigate to the Database section of the [Firebase console](https://console.firebase.google.com/project/_/database). You'll be prompted to select an existing Firebase project. Follow the database creation workflow.

3. Select a starting mode for your Cloud Firestore Security Rules:

   ***Test mode***
   Good for getting started with the mobile and web client libraries, but allows anyone to read and overwrite your data. After testing, make sure to 
   review the [Secure your data](https://firebase.google.com/docs/firestore/quickstart#secure_your_data) section.

   To get started with the web, iOS, or Android SDK, select test mode.

   ***Locked mode***
   Denies all reads and writes from mobile and web clients. Your authenticated application servers (C#, Go, Java, Node.js, PHP, Python, or Ruby) can 
   still access your database.

To get started with the C#, Go, Java, Node.js, PHP, Python, or Ruby server client library, select locked mode.

4. Select a [location](https://firebase.google.com/docs/firestore/locations#types) for your database.

   * This location setting is your project's [default Google Cloud Platform (GCP)](https://firebase.google.com/docs/firestore/locations#default-cloud-location) resource location. Note that this location will be used for GCP services 
   in your project that require a location setting, specifically, your default [Cloud Storage](https://firebase.google.com/docs/storage) bucket and your [App Engine app](https://firebase.google.com/docs/firestore/locations#default-cloud-location) (which is required if you use 
   Cloud Scheduler).

   * If you aren't able to select a location, then your project already has a default GCP resource location. It was set either during project creation or 
   when setting up another service that requires a location setting.

***Warning***: After you set your project's default GCP resource location, you cannot change it.
Click Done.

5. Click done

For more details click [Here](https://firebase.google.com/docs/firestore/quickstart)

**Use our custom creator (Comming Soon)**
=======================================================================================

1. Go to [BIMSOCket website](https://bimsocket.rocks/)

2. Go to Get started

3. Click on create a Database Automatically and follow the steps