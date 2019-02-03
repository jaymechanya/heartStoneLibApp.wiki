In the completed repo, have to install Angular-devkit in order to run `ionic serve`

`npm install --save-dev @angular-devkit/build-angular`

---

### Heartstone Card Database
http://hearthstonelabs.com/cards#lang=enUS

https://www.hearthpwn.com/

---

`@Injectable()` is for service

`@Component()` is for page/component

Normally component will have objects inside

`@Component({`

  `selector: 'toast-example',`

  `templateUrl: 'toast-example.html',`

  `styleUrls: ['./toast-example.css'],`

`})`

---

### To update ionic version

`npm i -g ionic`

---

### Install Ionic Storage

`ionic cordova plugin add cordova-sqlite-storage`

You may somehow opout, open another terminal an run `ionic telemetry on` to be able to add the plugin

`npm install --save @ionic/storage`

---

With Cordova, it cannot be recognized by the browser so you need to add browser with this command

`ionic cordova platform add browser` 

