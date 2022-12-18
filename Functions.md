# listContainers()

Function listContainers() lists all currently running containers.

### Example:
```js
import { Docker } from "../src/index.js"
let docker = new Docker();

console.log(await docker.listContainers());
```

### Output:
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

### Parameters:
This function doesn't have any parameters.

# clearContainers()

# createContainer()

# startContainer()
