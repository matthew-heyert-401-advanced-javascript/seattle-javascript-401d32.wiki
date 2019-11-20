## REACT TESTING AND DEPLOYMENT NOTES

* SHALLOW RENDERING
  - Useful for testing a component as a unit
  - ensures that tests aren't indirectly aserting behavior on child components

* STATIC RENDERING
  - Uses Enzyme's render function to generate HTML from your React tree
  - returns a wrapper similar to mount and shallow; however uses a third party service - Cheerio - to parse and traverse HTML.

* Full Rendering
  - ideal for use cases where you have components that may interact with DOM APIs or need to test components that are wrapped in higher order components.
  - requires that a full DOM API be available at the global scope.
    - it must be run in an environment that at least “looks like” a browser environment
    - If you do not want to run your tests inside of a browser, the recommended approach to using mount is to depend on a library called jsdom which is essentially a headless browser implemented completely in JS.

  * Snapshot Testing
    - useful whenever you want to make sure your UI does not change unexpectedly.
    - Example
      - A typical snapshot test case for a mobile app renders a UI component, takes a snapshot, then compares it to a reference snapshot file stored alongside the test. The test will fail if the two snapshots do not match