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

2)Now in your service class get the json data read from file using
`import * as supportData from './api/supportData.json';  `

3)Test it 
console.log(supportData);  