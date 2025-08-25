# XstoreV22

## Getting started

```
Project V22 is using LFS.so we need to execute command. Make sure you have install GIT tool in your machine.
git lfs install

cd xstorev22
git clone http://192.168.3.69:8888/root/xstorev22.git. Kindly use Tortise Git and from UI do the Git clone.

```

## Database Build

In Local Config build.properties should be modify to change the database url, userinfo
If any issue is there with database not creating db then uncomment the first line defined in db_create.sql etc. in Oracle folder.

```

## Application Run Build

[system.properties should be modify to change the database url, userinfo]
In xstore.properties all the customization property should go.

## Classic XStore Launch

Run the launcher xstore (OLB).

## New Desktop Launch 

In xstore.properties enable this for dtv.location.device.formfactor=newdesktop
Launch the server component using the Eclipse launcher olb_pos/launchers/XstoreNewDesktopSrv (XYZ).launch.
The client component is the Xstore Electron application (this client UI application is used for both New Desktop systems, and Thin Client systems).
Launch the client component using the ant target run-newdesktop-client, run-thinclient-client in olb_pos/build.xml.
To kill the Xstore Electron for new desktop, delete its "anchor file":olb_pos/tmp/xstore-electron.anchor.

## XMobile Launch

XMobile the setting should be xstore.application.type=MOBILE_SERVER and for newdesktop xstore.application.type=NEW_DESKTOP
[xstore_mobile.properties] should only contain dtv.location.terminalNumber=5. Any other file does not work.
URL of Xmobile is changed to https://localhost:8443/xstoremgwt/XstoreShell.html

## Rest API
Run the launcher Xstore (OLB) REST Services. This uses application.yml file, In Development the https is disabled.
Rest API will be opened in browser http://localhost:8445/openapi
