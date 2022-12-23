# listContainers()

Function listContainers() lists all currently running containers.

### Example
```js
import { Docker } from "../src/index.js"
let docker = new Docker();

await docker.listContainers();
```

### Output
```js
[
   {
      Id: '886fddde84b7d8bf78e66fa3968144fbb029f57f7f6fec0dec1694f4c2c0f330',
      Names: [ '/my_lovely_container' ],
      Image: 'alpine',
      ImageID: 'sha256:b2cce0f0dbe61be2d8aa8228e6cfc757064cde399198b877e50fdf57beda2c12',
      Command: '/bin/sh',
      ...
   }
]
```

### Parameters
This function doesn't have any parameters.




# clearContainers()

Function clearContainers() removes all stopped containers.

### Example
```js
import { Docker } from "../src/index.js"
let docker = new Docker();

await docker.clearContainers();
```

### Output
```js
{
  ContainersDeleted: [
    '886fddde84b7d8bf78e66fa3968144fbb029f57f7f6fec0dec1694f4c2c0f330'
  ],
  SpaceReclaimed: 0
}
```

### Parameters
This function doesn't have any parameters.




# createContainer()

Function createContainer() creates new container.

### Example
```js
import { Docker } from "../src/index.js"
let docker = new Docker();

await docker.createContainer(options);
```

### Output
```js
{
  Id: '2bb0aec6fb613ded1fa3e3714c12a1040eeb347441267dcf4dc5353e9a35440a',
  Warnings: []
}
```

### Parameters
```js
let options = {

   start: true, // automatically starts the container
   image: "alpine", // name of the image you want to use for the container 
   name: "my_lovely_container", // name for the container
   entrypoint: "/bin/bash", // enetrypoint (default is "/bin/sh")
   ports: [ { host: "80", container: "8080" } ], // map ports
   memory: 1000000000, // sets hard limit for containers memory (in bytes)
   memoryReservation: 100000000 // sets soft limit for containers memory (in bytes)

}
```




# startContainer()

Function startContainer() starts created container.

### Example
```js
import { Docker } from "../src/index.js"
let docker = new Docker();

await docker.startContainer(option);
```

### Parameters
```js
let option = "f1fa5149137662e7812fcfd934104a4d28870ee2a4979b79901badd9ab9c3d1f" // id of the created container 
```




# stopContainer()

Function stopContainer() stops created container.

### Example
```js
import { Docker } from "../src/index.js"
let docker = new Docker();

await docker.stopContainer(option);
```

### Parameters
```js
let option = "f1fa5149137662e7812fcfd934104a4d28870ee2a4979b79901badd9ab9c3d1f" // id of the created container 
```

# renameContainer()

Function renameContainer() renames created container.

### Example
```js
import { Docker } from "../src/index.js"
let docker = new Docker();

await docker.renameContainer(options);
```

### Parameters
```js
let options = {

   id: "f1fa5149137662e7812fcfd934104a4d28870ee2a4979b79901badd9ab9c3d1f", // id of the created container 
   name: "new-name" // new name for the container

}
```
