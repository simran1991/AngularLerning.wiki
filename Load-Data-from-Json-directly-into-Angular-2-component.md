Welcome to the Angular 2 Learning wiki!

1)Load data from json.
            create typings.d.ts file in root folder(where index.html reside).
            put following code there
            <pre>   
                    declare module "*.json" {  
                        const value: any;  
                        export default value;  
                     }
             </pre>  
<pre>
Now in your service class get the json data read from file using 
</pre>
`import * as supportData from './api/supportData.json';  `

Test it 
console.log(supportData);  