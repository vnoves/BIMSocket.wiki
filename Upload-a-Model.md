**FireBase Uploader**
======================================================
1. Go to [FireBase console](https://console.firebase.google.com/)
2. Select your database
3. Go to Database on the left
4. If you have not created a collection select "Create collection"
5. If you have not added a document select "Add Document"
6. Select "Start Collection" and upload your document

<img src='https://github.com/vnoves/BIMSocket/blob/master/Socket/Resources/FirebaseStructure.PNG' width='600' alt='Conections logo' />

7. You are all set


**Revit Uploader**
======================================================

1. Open a Revit Model
2. Go to a 3D view
3. Make sure you have a credentials.json file in C:\Users\yourname\AppData\Roaming\Autodesk\Revit\Addins\2020 with the following informtion
```
{
    "apiKey": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "authDomain": "yourdataBase.firebaseapp.com",
    "databaseURL": "https://yourdataBase.firebaseio.com",
    "projectId": "yourdataBase-db",
    "storageBucket": "yourdataBase.appspot.com",
    "messagingSenderId": "xxxxxxxxxxxx",
    "appId": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",
    "measurementId": "xxxxxxxxxxxx"
}
```
3. Select the export button under Addins>>BIMSocket>>Export Model

<img src='https://github.com/vnoves/BIMSocket/blob/master/Socket/Resources/BIMSocket.PNG' width='250' alt='Conections logo' />

4. You have just exported your model to the Database. Remember that if there was a previous model uploaded will be overridden