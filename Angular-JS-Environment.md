This page will explain how to get an Angular JS environment setup suitable for development on Geoprism.

(TODO still incomplete)

In general, our maven tasks should automatically compile the ng2 source. If for some reason you need to compile it manually, here's how you can from command line:

1. Install nodejs (should come with npm)
2. cd to the ng2 directory in you web project
3. From command line run `npm install`. This will automatically pull all our project's dependencies using the npm package manager.
4. Install typings (https://www.npmjs.com/package/typings)
5. Install lodash into typings: `typings install lodash`
6. You can now compile the angular source code with `npm run build`