#Welcome to the Blackhole Wiki!

This wiki will be used to document this application, its features, how it works, how you can use it, and how you can help make it better. The documentation here will be changing periodically so please come back for updates.

##What is Blackhole?

Blackhole is an Enterprise-Level Double-Entry Accounting system that runs in a web browser and when hosted publicly could be used by enterprises, small business owners, entrepreneurs, consultants, multiple accountants, bookkeepers, or anyone that has been preauthorized to use the application and its data. If this application is hosted publicly, it can be made available on the world-wide web (Internet) and accessible anywhere. The application will be hosted soon for demonstration and public awareness. Stay tuned. We hope to replace that little green box many businesses buy every year.

##Technical Architecture

The blackhole application is a JHipster-generated Spring-Boot application that uses Java on the back-end (REST-API) and Google's AngularJS (Javascript) for its presentation to its users. I started this application to learn how to write web applications better using AngularJS. Currently, there are great changes coming with the release of AngularJS v2.0 however this application is using version 1.5.5 as of this writing. AngularJS is more responsive than the outdated Java MVC frameworks such as Struts, Tapestry, JSF, and Spring MVC. 

I firmly believe that Java now ends with the RestController. This application names its REST controller EntityResource.java and implements the controller using Spring. JHipster generates a LOT of code and there is no reason for me to change the naming convention. I am, however customizing everything as I add domain entities and feature improvements. JHipster can continue to generate new entities using a Yeoman sub-generator. There does come a time when JHipster scaffolding ends and you have to take the reins on new development.

I chose MySQL for data storage but the application can be changed to use other relational databases and even NoSQL choices such as Mongo or Cassandra. The schema is well kept using Liquibase.

Testing syntax hilight

```javascript
/**
* recommended
*
* no globals are left behind
*/

// logger.js
(function() {
    'use strict';

    angular
        .module('app')
        .factory('logger', logger);

    function logger() { }
})();
```