# Modules
In Modem.js, **modules** are JavaScript classes that extends its functionality.

To create one, here's the "skeleton":
````javascript
import { ModemCore } from "../modem_0.5-es.js";

class MyModule extends ModemCore {
    constructor(){
        this.Name = "My_Module"; // The name of your module. 
        this.Version = 1; // Change this to fit your convention.
        this.Description = ""; // Optional.
        this.myFunction = myFunction () => {
            log("Hello, World!");
        }
    }
}
````

To call the method in the above code, put this in your code:
````javascript
var YourVarNameHere = new MyModule();
YourVarNameHere.myFunction()
````