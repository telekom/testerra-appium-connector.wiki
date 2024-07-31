# Automate mobile browser 

The Appium connector will register additional browser configurations for `tt.browser`:
* `mobile_chrome`
* `mobile_safari` 

## Custom webdriver sessions

_(since 2.4)_

You can customize your mobile session with ``WEB_DRIVER_MANAGER.setUserAgent(..)``. The settings are used global

````java
import eu.tsystems.mms.tic.testframework.appium.Browsers;
import eu.tsystems.mms.tic.testframework.useragents.ChromeConfig;
...

@BeforeSuite
public void initCaps() {
    // Use the standard ChromeOptions
    WEB_DRIVER_MANAGER.setUserAgentConfig(Browsers.mobile_chrome, (ChromeConfig) options -> {
        options.setAcceptInsecureCerts(true);
    });
    
    //Use the standard SafariOptions
    WEB_DRIVER_MANAGER.setUserAgentConfig(Browsers.mobile_safari, (SafariConfig) options -> {
        options.setAcceptInsecureCerts(true);
    });        
}
````
