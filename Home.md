Welcome to the AngularLerning wiki!
Concepts tha i have learned yet in angular

1)load data from json.
            create typings.d.ts file in root folder(where index.html reside).
            put following code there
            <pre>`    
                    declare module "*.json" {  
                        const value: any;  
                        export default value;  
                     }`  
             </pre>  
        now in your service class get the json data read from file using 
                  import * as supportData from './api/supportData.json';  

test it 
console.log(supportData);  

2)arrow box in css:
     question was to make a box with arrow
     use following css
    <pre>
     .arrow{  
        width: 0;   
        height: 0; 
        border-left: 50px solid transparent;  
        border-right: 50px solid transparent;  
        border-top: 50px solid transparent;  
        border-bottom: 50px solid black;  
     }  
    </pre>