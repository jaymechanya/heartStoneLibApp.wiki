Welcome to the heartStoneLibApp wiki! This is Jayme Chanya. Here I will keep adding more details about Ionic itself and projects notes. Have a great ionic day!! 👻
### Let's get to know about Ionic
Ionic is a complete open-source SDK for hybrid mobile app development created by Max Lynch, Ben Sperry and Adam Bradley of Drifty Co. in 2013. The original version was released in 2013 and built on top of AngularJS and Apache Cordova. The more recent releases, known as Ionic 3 or simply "Ionic", are built on Angular. Ionic provides tools and services for developing hybrid mobile apps using Web technologies like CSS, HTML5, and Sass. Apps can be built with these Web technologies and then distributed through native app stores to be installed on devices by leveraging Cordova.

----

### Command Line Guide
##install node.js by using LTS version (https://nodejs.org)

`npm install -g ionic cordova`

`ionic start heartStoneLib tabs --type=angular`

##cd to project dir

`npm i -D -E @ionic/lab`

`ionic serve --lab` /*Show application in both Android and iOS view --port=8200*/

`ionic serve` /*-- Show application in full screen for inspection--port=8100*/

##Copy a directory from Github using SSH (You have to create your SSH before)

`git clone git@github.com:Jerga99/heartStoneLib-starter.git heartStoneApp`

##Change git remote on Github to your own repository

`git origin -v` /*To check git origin*/

`git remote rm origin`

`git remote add origin https://github.com/jaymechanya/heartStoneLibApp.git` /*Adding your own repo*/

`git push -u origin master`

##Install Angular to configure app routing and some other app functionalities

`npm install -g @angular/cli`

##To generate a page

`ionic generate page card(folder)/card-listing(page)`

----

with love by **Jayme Chanya**