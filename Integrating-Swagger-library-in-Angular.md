This guide is same for integrating Swagger as well as any external JS library/Module
1) Add library css file if any in external projects angular-cli.json under styles attribute as below:
<pre>
"styles": [
        "styles.scss",
        "../node_modules/swagger-ui-dist/swagger-ui.css"
      ]
</pre>

2)Include Library JS file in angular-cli.json as below:
<pre>
 "scripts": ["../node_modules/swagger-ui-dist/swagger-ui-bundle.js",
             "../node_modules/swagger-ui-dist/swagger-ui-standalone-preset.js"]
</pre>

3)Making Module/library part of angular environment using polyfills:
add below code in pollyfills.ts
<pre>
import {SwaggerUIBundle, SwaggerUIStandalonePreset} from 'swagger-ui-dist';

export const swaggerUIBundle = SwaggerUIBundle;
export const swaggerUIStandalonePreset = SwaggerUIStandalonePreset;
</pre>

4)Now library is ready to be used in any component in Angular
Example
Care should be taken using this.el in angular component You need to use ElementRef for this purpose
<pre>
import { Component, AfterViewInit, ElementRef} from '@angular/core';
import { swaggerUIBundle, swaggerUIStandalonePreset } from '../../polyfills';
@Component({
  selector: 'app-swagger',
  templateUrl: './swagger.component.html',
  styleUrls: ['./swagger.component.scss']
})
export class SwaggerComponent  implements AfterViewInit {

  constructor(private el: ElementRef) { }
  ngAfterViewInit() {
    const ui = swaggerUIBundle({
      url: 'http://localhost:3000/swagger.json',
      domNode: this.el.nativeElement.querySelector('.swagger-container'),
      deepLinking: true,
      presets: [
        swaggerUIBundle.presets.apis,
        swaggerUIStandalonePreset
      ],
      plugins: [
        swaggerUIBundle.plugins.DownloadUrl
      ],
      layout: 'StandaloneLayout'
    });
  }
}
</pre>
