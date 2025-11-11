---
title: H2 Database Sample Overview
---
# Overview of the H2 Database Sample

The H2 Database Sample demonstrates the integration and usage of the H2 in-memory database within the project. It provides a practical example of how to configure, set up, and interact with the H2 database alongside the application, enabling temporary data persistence during runtime.

# Purpose of the Sample

This sample is designed to illustrate the essential steps for incorporating an in-memory H2 database into an application. It covers database setup, connection management, and executing SQL operations, which are fundamental for scenarios requiring transient data storage without the overhead of a full external database.

# Configuration and Build Setup

The sample includes Gradle build scripts that manage the necessary dependencies and build configurations to support H2. These scripts ensure that the H2 database library is correctly included and that the project is properly built to enable database functionality.

# Using the H2 Database in the Application

Within the application code, the H2 database connection is configured by establishing a connection object. This connection is used to prepare and execute SQL statements, allowing the application to perform queries and updates on the in-memory database. The sample emphasizes safe resource management by using constructs such as 'use' blocks to automatically close connections and statements, preventing resource leaks.

<SwmSnippet path="/h2/src/main/kotlin/io/ktor/samples/plugins/MessageBoard.kt" line="25">

---

A concrete example of the H2 Database Sample usage is found in the <SwmToken path="h2/src/main/kotlin/io/ktor/samples/plugins/MessageBoard.kt" pos="13:2:2" line-data="class MessageBoard(application: Application) {">`MessageBoard`</SwmToken> plugin. Here, the database connection is utilized to execute a SQL query that selects all messages stored in the database. The code demonstrates acquiring a connection, preparing a statement, executing the query, and iterating over the result set to retrieve and process data. This example highlights how to perform database operations safely and efficiently within the application context.

```kotlin
        db.connection.use {
            it.prepareStatement("SELECT * FROM messages").use { stmt ->
                stmt.executeQuery().use { rs ->
                    return rs.readMessages()
                }
            }
        }
    }

    fun post(text: String) {
        db.connection.use {
            it.prepareStatement("INSERT INTO messages (text, date) VALUES (?, ?)")
                .use { stmt ->
```

---

</SwmSnippet>

# Summary

Overall, the H2 Database Sample serves as a clear and practical guide for developers to understand how to integrate and use an in-memory H2 database in their applications. It covers configuration, dependency management, connection handling, and executing SQL operations, all demonstrated through a real-world example in the <SwmToken path="h2/src/main/kotlin/io/ktor/samples/plugins/MessageBoard.kt" pos="13:2:2" line-data="class MessageBoard(application: Application) {">`MessageBoard`</SwmToken> plugin.

&nbsp;

*This is an auto-generated document by Swimm 🌊 and has not yet been verified by a human*

<SwmMeta version="3.0.0" repo-id="Z2l0aHViJTNBJTNBS290bGlua3Rvci1zYW1wbGVzJTNBJTNBR29waW5hdGhyZWRkeTY2" repo-name="Kotlinktor-samples"><sup>Powered by [Swimm](https://app.swimm.io/)</sup></SwmMeta>
