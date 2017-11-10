## How to Debug Angular-PatternFly Components in WebStorm

You will need to install a JetBrains browser plug-in/extension.  I use this [JetBrains Chrome Extension](https://chrome.google.com/webstore/detail/jetbrains-ide-support/hmhgeddbohgjknpmjagkdomcpobmllji?utm_source=chrome-app-launcher-info-dialog)

1. Run -> Edit Configuration… -> "+" Javascript:
![image](https://user-images.githubusercontent.com/12733153/32674222-6255f320-c620-11e7-8dd7-d85478d89e79.png)

2. `grunt serve` or click on ‘serve’ in [WebStorm’s Grunt panel](#run-grunt-tasks-within-webstorm).

3. Run -> Debug… -> ‘ngdocs’.  Should launch a second browser window with top yellow debug bar which says "JetBrains IDE Support" is debugging this browser”:

![image_2](https://user-images.githubusercontent.com/12733153/32673922-fa400704-c61e-11e7-9b96-06df9262f7fe.png)

4. Open up `docs/grunt-scripts/angular-patternfly.js` which is a single file which contains all the angular-patternfly components, find component code, set breakpoint by clicking in left hand gutter, next to line you want to WebStorm to break for.

5. In the browser with the yellow debug bar, click on the ngDoc example for the component.  Should stop at breakpoint in component:
![image_4](https://user-images.githubusercontent.com/12733153/32673920-fa1b1e30-c61e-11e7-966c-c54a107760e1.png)

## How to Debug Unit Tests in WebStorm

You will need to install a JetBrains browser plug-in/extension.  I use this [JetBrains Chrome Extension](https://chrome.google.com/webstore/detail/jetbrains-ide-support/hmhgeddbohgjknpmjagkdomcpobmllji?utm_source=chrome-app-launcher-info-dialog)

1. In WebStorm:  Run -> Edit Configurations.  Click on top green "+", select Karma.  Fill in as follows:
![image_0](https://user-images.githubusercontent.com/12733153/32673924-fa6e1fcc-c61e-11e7-9d18-074454cd0824.png)

2. Open up a test file in the test directory, set a breakpoint:
![image_1](https://user-images.githubusercontent.com/12733153/32673923-fa51118e-c61e-11e7-98e3-71377971c5b0.png)

3. Run -> Debug… -> ‘a-pf unit tests’ (or whatever you named the debug config)

4. Should see a browser window open with yellow bar on top which says "JetBrains IDE Support" is debugging this browser”:

![image_2](https://user-images.githubusercontent.com/12733153/32673922-fa400704-c61e-11e7-9b96-06df9262f7fe.png)

*I use this [JetBrains Chrome Extension](https://chrome.google.com/webstore/detail/jetbrains-ide-support/hmhgeddbohgjknpmjagkdomcpobmllji?utm_source=chrome-app-launcher-info-dialog)

In WebStorm it should stop on the breakpoint:

![image_3](https://user-images.githubusercontent.com/12733153/32673921-fa2ac556-c61e-11e7-8c66-db79525355ba.png)

## How to Debug Component and NgDoc example code in Chrome

### Debug Angular-PatternFly Component in Chrome

*Note: This is an alternative to debugging the component in WebStorm as described in previous section.*

1. angular-patternfly> `grunt serve`

2. In Chrome, left click -> Inspect -> Sources Tab.  Open up `grunt-scripts\angular-patternfly.js` which is a single file which contains all the angular-patternfly components.  Search for a component and set a breakpoint in the file, then click on that component’s ngDoc link, should stop at breakpoint. 
![image](https://user-images.githubusercontent.com/12733153/32674554-c18738d0-c621-11e7-9e8e-34651deb8f61.png)

**_Note_**: this is the source code for the component, to debug ngDoc example code see 
[How to Debug ngDoc example code in Chrome](#how-to-debug-ngDoc-example-code-in-chrome)

### How to Debug ngDoc example code in Chrome

1. The ngDoc example code is actually commented out in the source files, so we can’t set a breakpoint there.  To actually set a breakpoint in the ngDoc example for the component you must first click on it’s link in the ngDocs, once that is done you’ll notice a new Javascript file is generated for that ngDoc under Sources -> (no domain).  Click on the new js partial file which was just generated and set a breakpoint.  Now reload the ngDoc example, breakpoint should be hit:

![image](https://user-images.githubusercontent.com/12733153/32674657-23117232-c622-11e7-8754-8e2ab175d49f.png)

## Run Grunt Tasks within WebStorm

![image_5](https://user-images.githubusercontent.com/12733153/32673919-fa0a2c9c-c61e-11e7-9778-e16dcbef376e.png)

## Git Version Control from Within WebStorm

![image_6](https://user-images.githubusercontent.com/12733153/32673918-f9f933b0-c61e-11e7-9a63-25f2dcd8063b.png)
