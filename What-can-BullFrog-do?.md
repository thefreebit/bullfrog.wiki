## Table of contents

* [Summary](#summary)
* [Transactiosns Tab](#transactions)
* [JVM Tab](#jvm)
* [Errors Tab](#errors)

## Summary

Artifactory has many potential resource bottlenecks. These include memory, CPU, threads, database connections and various others. BullFrog can track all of these and many other aspects of Artifactory. You can, for example, see if a particular (user initiated) call is made very often or if a certain request or background task is taking an inordinate amount of time. The below guide will help you track and interpret these metrics.

## Transactions Tab

The **Transactions** tab lets you track:
* Various aspects of user made calls, including
  * Throughput (requests per minute)
    * You can use this to track your peak hours and your most requested resources
  * Requests by time
    * You can use this to see which requests take the longest and/or are called the most often
* Background tasks
  * You can see what background tasks are consuming the most time/resources
* Slow queries to the database associated with user requests and background tasks
![Transaction Tab](http://res.cloudinary.com/thefreebit/image/upload/v1511657889/transaction_lmuzml.png)

## JVM Tab

The **JVM** tab lets you track:

* Resources
  * Memory
    * System 
    * JVM
  * CPU
  * Tomcat threads
  * Database connections
  * Anything else exposed via MBeans
    * See the `MBeans Tree` page for all the available metrics
    * To actively track a metric that is not already tracked, go to **UI** -> **Config** -> **Gauges**

## Errors Tab

The **Errors** tab lets you track:

* Errors from user calls (such as HTTP 50x)
* Errors from background and startup processes
* A list of the most common errors 
* Errors include stack traces and associated log entries
