## Running a local dev front-end environment for Angular 2+
GeoPrism uses the cargo-run launch to start a local dev server. To develop in a local Angular 2+ environment you must:
1. make sure ng2-dev is added to the list of profiles in the launch. 
2. CD into the geoprism/geoprism-web/src/main/ng2 dirctory and run 'npm run build'.

This should result in your Angular 2+ source being read on localhost so you can see changes without having to restart the server.


## Compiling Angular 2+ source manually
In general, our maven tasks should automatically compile the ng2 source. If for some reason you need to compile it manually, here's how you can from command line:

1. Install nodejs (should come with npm)
2. cd to the ng2 directory in you web project
3. From command line run `npm install`. This will automatically pull all our project's dependencies using the npm package manager.
4. Install typings: `npm install typings`
5. Install lodash into typings: `typings install lodash`
6. You can now compile the angular source code with `npm run build`