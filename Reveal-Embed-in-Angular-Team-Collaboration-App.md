# Reveal SDK Client in Angular

This project was generated with [Infragistics App Builder Code Gen](https://www.infragistics.com/products/indigo-design/app-builder).

## Development server

Run `npm start` to build the application, start a web server and open the application in the default browser. The application will open in `http://localhost:4200/` by default.

## Build

Run `npm run build` to build the application into an output directory.

# Step-By-Step Instructions
The following is a step-by-step to recreate this app from scratch (using the Team Collaboration template from App Builder).

# Step 1
1. Add a folder named Reveal under the Assets folder</br>
2. Add the Client SDK files to this newly created folder from the installed SDK folder under `C:\Users\Public\Documents\Infragistics\Reveal\SDK\Web\JS\Client`

# Step 2
Manually add the scripts to `Angular.json`

CSS Section
```plaintext
"./node_modules/quill/dist/quill.snow.css"
```

Scripts Section
```plaintext
"./node_modules/jquery/dist/jquery.js",
"./node_modules/dayjs/dayjs.min.js",
"./node_modules/quill/dist/quill.min.js",
"src/assets/Reveal/infragistics.reveal.js"
```

Run this command in Terminal to install dependencies
```plaintext
npm install quill dayjs snow jquery --save
```
# Step 3
Add the server reference in Index.html.  Make sure the localhost address matches the .NET Core server that is running.
```plaintext
<script>
  // use this for your own apps if you don't want to set up a server
  //window.IGAppBaseURL =  "https://samples.revealbi.io/upmedia-backend/reveal-api/";
  window.IGAppBaseURL =  "https://localhost:44333/";
</script>
```
# Step 4
In the dashboard-viewer.component.ts update the imports
```plaintext
import { Component, ViewChild, ElementRef, OnInit } from '@angular/core';
import { ActivatedRoute } from '@angular/router';

declare let $: any;
```
Update the remainder of the file to load the dashboard file
```plaintext
export class DashboardViewerComponent implements OnInit  {
  @ViewChild('reveal') el: ElementRef;
  private revealView: any;

  constructor(private route: ActivatedRoute)
  {
  }

  ngOnInit() {
     //let id = this.route.snapshot.paramMap.get("id");
     //uppercase the id so it matches the dashboard id on the server
     let id="Sales";
     id = id[0].toUpperCase() + id.substring(1);

     $.ig.RevealUtility.loadDashboard(id, (dashboard) => {
       this.revealView = new $.ig.RevealView(this.el.nativeElement);
       $.ig.RevealSdkSettings.theme = new $.ig.MountainDarkTheme();
       this.revealView.canEdit = 'true';
       this.revealView.dashboard = dashboard;
     }, (err) => {
       console.error('revealView', err);
     });
   }
}
```
# Step 5
Add the div to render the dashboard in the `dashboard-viewer.component.html`
```plaintext
<div #reveal style="height: 675px; width: 97%; position:relative;"></div>
```
# Step 6
If there are errors that indicate variables are not defined in the `dashboard-viewer.component.ts`, check the `tsconfig.json` file looks like this
```plaintext
/* To learn more about this file see: https://angular.io/config/tsconfig. */
{
  "compileOnSave": false,
  "compilerOptions": {
    "baseUrl": "./",
    "outDir": "./dist/out-tsc",
    "sourceMap": true,
    "declaration": false,
    "downlevelIteration": true,
    "experimentalDecorators": true,
    "moduleResolution": "node",
    "importHelpers": true,
    "target": "es2015",
    "module": "es2020",
    "lib": [
      "es2018",
      "dom"
    ]
  },
  "angularCompilerOptions": {
    "enableI18nLegacyMessageIdFormat": false
  }
}
```

# Step 9
To add navigation of the existing thumbnail views in `dashboards.component.html`, add `sales`, `marketing` and `campaigns` in the `RouterLink`
``` plaintext
 <igx-card type="elevated" routerLink="/dashboard-viewer/marketing" class="card">
```
# Step 10
Update the app-routing.module.ts with a new route for `dashboard-viewer`

``` plaintext
  { path: 'dashboard-viewer/:id', component: DashboardViewerComponent },
```

# Step 8
Run `npm install` in your terminal, then `npm start` to run the application.

