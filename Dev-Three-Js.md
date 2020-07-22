**Access the viewer**
=========================================================================

The three Js viewer is hosted on https://viewer.bimsocket.rocks/

You have to drop a json file with the following information on the loader

```json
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
<img src='https://github.com/vnoves/BIMSocket/blob/master/Socket/Resources/ViewerFiler.PNG' width='450' alt='viewer loader' />
<img src='https://github.com/vnoves/BIMSocket/blob/master/Socket/Resources/ViewerSnapshot.PNG' width='450' alt='viewer loader' />

**Development**
=========================================================================

We use the following libraries to call Firebase

```javascript

<!-- FIREBASE CONFIG -->
<!-- The core Firebase JS SDK is always required and must be listed first -->
<script src="https://www.gstatic.com/firebasejs/7.16.0/firebase-app.js"></script>

<script src="https://www.gstatic.com/firebasejs/7.16.0/firebase-analytics.js"></script>

<script src="https://www.gstatic.com/firebasejs/7.16.0/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/7.16.0/firebase-firestore.js"></script>

```
We use the following function to load the Json file

```javascript
function loadModel(modelName) {
    var loader = new THREE.ObjectLoader();
    var loadedModel = {name : modelName};
    // Get model from firebase for the first time
    db.collection('models').doc(modelName).get().then(function(doc) {
        if (doc.exists) {
            model = doc.data();
            loader.parse(model,
                function (mod) {
                    lastMod = mod;
                    modelObj = mod;
                    mod.castShadow = true;
        
                    //Adjust the camera location to the max bouding from object
                    var bbox = new THREE.Box3().setFromObject(mod);
                    var maxObjectDistance = Math.max(bbox.max.z, bbox.max.x, bbox.max.y);
                    camera.position.z = maxObjectDistance
                    camera.position.x = bbox.max.x;
                    camera.position.y = bbox.max.y;
            
                    //Adjust the camera near plane and max/min zoom for controls
                    var averageSizes = ((bbox.max.z + bbox.max.x +  bbox.max.y)/3)*0.01;
                    camera.near = averageSizes;
                    controls.minDistance = averageSizes*1.2;
                    controls.maxDistance = maxObjectDistance*4;
                    camera.updateProjectionMatrix();
                    
                    scene.add(mod);  
                    loadedModel.scene = mod;       
                }
            );
        } else {
            console.log("No such document!");
            modelName = prompt("Error with model name, please try again", "test1");
            loadModel(modelName);
        }
    }).catch(function(error) {
        console.log("Error getting document:", error);
    });
```

We use the following code to upload our model

```javascript
     var localModel = modelObj.toJSON();
            db.collection('models').doc(modelName).update(localModel);
            DesactivateToggleMove();
```