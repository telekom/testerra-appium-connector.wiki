# Using digital.ai Continious Testing platform as Appium server

For digital.ai Continious Testing platform (former Experitest SeeTest) as Appium platform we provide the additional module ``appium-seetest`` with the following features:

* Video support
* Define Appium version

Gradle:

```groovy
implementation 'io.testerra:appium-seetest:2.4'
```

Maven:

```xml
<dependency>
    <groupId>io.testerra</groupId>
    <artifactId>appium-seetest</artifactId>
    <version>2.5</version>
</dependency>
```

## Video support

Add the following properties:

```properties
# Comes from Testerra
tt.screencaster.active=true
# Optional for get a video for every test
tt.appium.seetest.video.onsuccess=true
```

## Appium version

Add the following property:

```properties
tt.appium.seetest.appium.version=2.2.2
```

or with ``AppiumDriverRequest``

`````java
AppiumDriverRequest request = new AppiumDriverRequest();
request.getMutableCapabilities().setCapability("appiumVersion", "2.2.2");
`````

## Properties

| Property                                 | default | Description                                 |
|------------------------------------------|---------|---------------------------------------------|
| tt.appium.seetest.video.onsuccess        | false   | Get a video for passed tests.               |
| tt.appium.seetest.video.onfailed         | true    | Get a video for failed tests.               |
| tt.appium.seetest.video.download.timeout | 20 sec  | Set the timeout for video download.         |
| tt.appium.seetest.appium.version         | na.     | Set the Appium version of SeeTest platform. |
