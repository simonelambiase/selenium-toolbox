# selenium-toolbox

A thin wrapper around **Selenium WebDriver** that simplifies test automation, web scraping and other browser-driven tasks. It handles driver creation, common element interactions and optional persistence of results.

## Features

- Create a driver for **Chrome**, **Firefox** or **Edge** from a `DriverType` or a configuration object.
- Helper methods on `DriverHandler`: open URLs, click, fill inputs, find elements by `By`, by text or by tag.
- Network tracking support (`enableNetworkTracking()`).
- Pluggable persistence layer with implementations for JSON, SQLite, MySQL/MariaDB and MongoDB.

## Requirements

- Java 11+
- Maven
- A driver binary for your browser (ChromeDriver, GeckoDriver or msedgedriver) available on the path configured in `resources/config_default.properties`.

## Installation

The library is not yet published on Maven Central. To use it, clone the repository and install it locally:

```bash
git clone https://github.com/simonelambiase/selenium-toolbox.git
cd selenium-toolbox
mvn -B install
```

Then add the dependency to your project's `pom.xml`:

```xml
<dependency>
    <groupId>it.simonelambiase.www</groupId>
    <artifactId>selenium-wrapper</artifactId>
    <version>1.0-SNAPSHOT</version>
</dependency>
```

## Quick example

```java
DriverHandler driver = DriverFactory.createDriver(DriverType.CHROME);
driver.openUrl("https://example.com");
driver.fillElementByText(driver.getElementByText("Search"), "selenium");
driver.clickElement(By.cssSelector("button[type='submit']"));
driver.closeDriver();
```

## Project layout

```
src/main/java/
├── driver/        # DriverFactory, DriverHandler, ElementsHelper
├── entities/      # Configuration and WebDriver configuration
├── persistence/   # PersistenceManager and its JSON, SQLite, MySQL, MariaDB, MongoDB implementations
└── utils/         # Logger and file helpers
resources/
└── config_default.properties
```

## Status

Work in progress. Public APIs may change before a stable release.

## Contributing

Clone the project, add it to your `pom.xml` and open an issue or pull request. Feedback is welcome.
