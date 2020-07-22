**Revit Uploader**
======================================================

1. Open a Revit Model
2. Go to a 3D view
3. Make sure you have a credentials.json file in C:\Users\yourname\AppData\Roaming\Autodesk\Revit\Addins\2020 with the following informtion

```{<br/>
    "apiKey": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",<br/>
    "authDomain": "yourdataBase.firebaseapp.com",<br/>
    "databaseURL": "https://yourdataBase.firebaseio.com",<br/>
    "projectId": "yourdataBase-db",<br/>
    "storageBucket": "yourdataBase.appspot.com",<br/>
    "messagingSenderId": "xxxxxxxxxxxx",<br/>
    "appId": "xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx",<br/>
    "measurementId": "xxxxxxxxxxxx"<br/>
```}<br/>

3. Select the export button under Addins>>BIMSocket>>Export Model

<img src='https://github.com/vnoves/BIMSocket/blob/master/Socket/Resources/BIMSocket.PNG' width='250' alt='Conections logo' />

4. You have just exported your model to the Database. Remember that if there was a previous model uploaded will be overridden