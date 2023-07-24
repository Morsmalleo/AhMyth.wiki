## <div align="center">Binding Prerequisites</div>
- [Apktool](https://GitHub.com/iBotPeaches/apktool)
- A properly configured, decompiled AhMyth payload
- Patience

<br></br>
## <div align="center">Boot Method</div>

01. Decompile the original application using *Apktool*.
```
apktool d original.apk
```
```
java -jar apktool.jar d original.apk
```
<br></br>

02. Enter the decompiled application folder and open the *AndroidManifest.xml* file in an editor such as *Visual Studio Code* or *Sublime*.
<br></br>

03. Copy the payload *Permissions* and features below, and inject them with the applications existing permissions, then save the file. Follow the dropdown example for further help.
```xml
Permissions here
```
<details>
  <summary>Permissions Injection</summary>

INFO HERE
<br></br>

- Before
Picture here
<br></br>

- After
Picture here
</details>
<br></br>

04. Copy the payload *Service* below, and inject it with the applications existing services, if there are no existing services in the original application's manifest then inject it ____, then save the file. Follow the dropdown example for further help.
```xml
Service here
```
<details>
  <summary>Service Injection</summary>

INFO HERE
<br></br>

- Before
Picture here
<br></br>

- After
Picture here
</details>
<br></br>

05. Copy the payload *Receiver* below, and inject it with the applications existing services, if there are no existing services in the original application's manifest then inject it ____, then save the file. Follow the dropdown example for further help.
```xml
Receiver here
```
<details>
  <summary>Receiver Injection</summary>

INFO HERE
<br></br>

- Before
Picture here
<br></br>

- After
Picture here
</details>
<br></br>

06. Head into the Decompiled APK folder of your AhMyth Payload and enter the `smali` directory.
<br></br>

07. Copy the payload folders inside the `smali` directory, excluding the `android` and `androidx` folders.
<br></br>

08. Head back into the decompiled application we're backdooring, and create a new *smali_classesX* directory (where *X* refers to the directory's respective numbering), click to the dropdown tab below to see more information about creating *smali_classesX* directories.

<details>
  <summary>Creating "smali_classes(X)" Directories</summary>

INFO HERE.
<br></br>

- Before
Picture here
<br></br>

- After
Picture here

</details>
<br></br>

09.
<br></br>

10.

<br></br>
## <div align="center">Activity Based Method</div>

01. Decompile the original application using *Apktool*.
```
apktool d original.apk
```
```
java -jar apktool.jar d original.apk
```
<br></br>

02. Enter the decompiled application folder and open the *AndroidManifest.xml* file in an editor such as *Visual Studio Code* or *Sublime*.
<br></br>

03. Copy the payload *Permissions* and features below, and inject them with the applications existing permissions, then save the file. Follow the dropdown example for further help.
```xml
Permissions here
```
<details>
  <summary>Permissions Injection</summary>

INFO HERE
<br></br>

- Before
Picture here
<br></br>

- After
Picture here
</details>
<br></br>

04. Copy the payload *Service* below, and inject it with the applications existing services, if there are no existing services in the original application's manifest then inject it ____, then save the file. Follow the dropdown example for further help.
```xml
Service here
```
<details>
  <summary>Service Injection</summary>

INFO HERE
<br></br>

- Before
Picture here
<br></br>

- After
Picture here
</details>
<br></br>

05. Copy the payload *Receiver* below, and inject it with the applications existing services, if there are no existing services in the original application's manifest then inject it ____, then save the file. Follow the dropdown example for further help.
```xml
Receiver here
```
<details>
  <summary>Receiver Injection</summary>

INFO HERE
<br></br>

- Before
Picture here
<br></br>

- After
Picture here
</details>
<br></br>

06. Locate the name of a suitable class for hook injection, you have three options when doing this, you can:

- A: Search the `<application>` tag for the `android:name` attribute containing the application's *Main Application Class* name.
- B: If option *A* proves unsuitable, then you can search the `<activity>` tag containing the first instance of both `android.intent.action.MAIN` & `android.intent.category.LAUNCHER` for the `android:name` attribute which contains application's *Main Launcher Activity Class* name.
- C: If both options *A* and *B* prove unsuitable, then you can search the `<activity-alias>` tags for the `android:name` attribute, one of these will contain application's *Main Launcher Activity Class* name.

> NOTE: Keep in mind that option *C* may prove to be quite time consuming for some applications because the output you get from this step is utilised when we start locating the `*.smali` file we're going to inject our hook into later on.

- Click the dropdown tab for further information and help.

<details>
  <summary>Suitable Main Class Name Location</summary>

INFO HERE

</details>
<br></br>

07.
<br></br>

08.
<br></br>

09.
<br></br>

10.