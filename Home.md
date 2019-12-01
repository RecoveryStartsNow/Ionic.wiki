### Welcome to the Ionic wiki!

## Useful commands

if you change resources icons splashscreen etc run
ionic cordova resources

ionic cordova build android --prod --release

ionic generate service services/sobriety-calculation

ionic generate class classes/addiction

ionic generate page gratitude-list

ionic generate component components/privacy-page

ionic start RecoveryStartsNow blank

ionic serve --devapp

git clone https://github.com/RecoveryStartsNow/RecoveryStartsNow

## Install moment and precise-range-plugin
npm install moment --save

npm install moment-precise-range-plugin --save

npm install --save @types/moment-precise-range-plugin

## Install pouchDB

npm install pouchdb --save

## Install Social Sharing

ionic cordova plugin add cordova-plugin-x-socialsharing

npm install @ionic-native/social-sharing

## Install cordova-build-increment
this provides a build hook to automatically increment the verion number in config.xml

npm install cordova-build-increment

then update ionic.config.json to 

`{`
  `"name": "RecoveryStartsNow",`
  `"integrations": {`
    `"cordova": {}`
  `},`
  `"type": "angular",`
  `"hooks": {`
    `"build:before": "./scripts/build-before.js"`
  `}`
`}`

and when building use

ionic cordova build android --aot --debug --verbose --no-platform-inc --no-inc

or

ionic cordova build android --prod --release --no-platform-inc --inc-version

## Other used plugins

ionic cordova plugin add cordova-plugin-admob-free

npm install @ionic-native/admob-free

ionic cordova plugin add cordova-plugin-tts

npm install @ionic-native/text-to-speech

npm install marked

npm install dompurify

## Possible Icons
freebsd-devil, no-smoking, wine, jet, heart-dislike, leaf, nuclear, planet, pulse, redo, rocket, speedometer, sad, happy, thumbs-down, thunderstorm, undo, flower

## Custom Icons
`<ion-icon src="/path/to/icon.svg"><ion-icon>`