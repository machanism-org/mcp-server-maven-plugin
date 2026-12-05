<!-- @guidance:
Generate or update the content as follows.
**Important:** If any section or content already exists, update it with the latest and most accurate information instead of duplicating or skipping it.
# Page Structure:
1. Header
   - Project Title: use from pom.xml
   - Maven Central Badge [![Maven Central](https://img.shields.io/maven-central/v/[groupId]/[artifactId].svg)](https://central.sonatype.com/artifact/[groupId]/[artifactId])
   - Bindex Badge [![bindex](https://img.shields.io/badge/bindex-blue.svg)](https://raw.githubusercontent.com/machanism-org/[artifactId]/refs/heads/main/bindex.json)
2. Introduction
   - Provide a comprehensive description of the GW Maven plugin, including its purpose and benefits.
   - Analyze java files in the `src/main/java/org/machanism/machai/mcp/maven` to inform the description.
   - Full description of purpose and benefits.
3. Overview
   - Explanation of the project function and value proposition.
   - Use the project structure diagram by the path: `./images/c4-diagram.png` (`src/site/puml/c4-diagram.puml`).
4. Goals
   - Table of plugin goals, their descriptions, and key parameters.
5. Getting Started
   - Prerequisites: List of required software and services.
   - Basic Usage: Example command to run the plugin.
   - Typical Workflow: Step-by-step outline of how to use the plugin.
6. Configuration
   - 
   - Table of configuration parameters, their descriptions, and default values.
7. Function Toools
   - Analyze classes in the folder: `src/main/java/org/machanism/machai/mcp/maven/tools` and use this information to create the page content but do not mentionad this as a package details.
   - If the function tool class is annotated with the `@SupportedFor` annotation, specify this in the description of the function tool methods.
   - Write a general description of the each functional tool.
8. Resources
   - List of relevant links (platform, GitHub, Maven).
-->

# MCP Server Maven Plugin

[![Maven Central](https://img.shields.io/maven-central/v/org.machanism.machai/mcp-server-maven-plugin.svg)](https://central.sonatype.com/artifact/org.machanism.machai/mcp-server-maven-plugin) [![bindex](https://img.shields.io/badge/bindex-blue.svg)](https://raw.githubusercontent.com/machanism-org/mcp-server-maven-plugin/refs/heads/main/bindex.json)

## Introduction

The **MCP Server Maven Plugin** integrates a Machai Model Context Protocol (MCP)
server into a Maven build. Its two aggregator goals create and start an HTTP MCP
server using the current Maven project's name, version, and base directory. The
`stateless` goal provides a stateless HTTP transport, while `streamable` provides
the streamable HTTP transport. This lets an MCP client use the configured Machai
server and its tools directly from a Maven invocation, without a separate
launcher or a manually assembled runtime command.

The plugin applies values from `params` as JVM system properties without replacing
properties that are already set, loads a `PropertiesConfigurator` from the
configured file, applies the project directory and port, registers the tools from
that configuration, and starts the selected server. Startup and configuration
failures are reported as Maven execution errors. These capabilities make the
plugin useful for local development, repeatable integration tests, demonstrations,
and build-driven automation. Since both goals are aggregators, a reactor build can
expose one server representing the build rather than starting one server per
module.

## Overview

A build engineer invokes one of the plugin goals through Maven. The selected Mojo
shares parameter handling and configuration loading through the common server
Mojo, then creates the corresponding Machai `HttpStatelessMcpServer` or
`HttpStreamableMcpServer`. It supplies the Maven project metadata, project
directory, configured port, and tools before starting the server. MCP clients
connect to the resulting HTTP endpoint, and the lifecycle tool can request a
delayed JVM shutdown after the client has finished its work.

The project structure and interactions are illustrated below. The source diagram
is maintained at `src/site/puml/c4-diagram.puml` and rendered for the site as
`./images/c4-diagram.png`.

![C4 component diagram for the MCP Server Maven Plugin](./images/c4-diagram.png)

## Goals

| Goal | Description | Key parameters |
| --- | --- | --- |
| `stateless` | Aggregator goal that creates, configures, and starts an `HttpStatelessMcpServer`. | `mcp.port`, `mcp.config`, `basedir`, `project`, and `params` |
| `streamable` | Aggregator goal that creates, configures, and starts an `HttpStreamableMcpServer`. | `mcp.port`, `mcp.config`, `basedir`, `project`, and `params` |

Both goals apply `params`, load the configuration file, create the server with
the Maven project's name and version, set the project directory and port, register
the configured tools, and start the server. The port is a required Maven
parameter. A failure to load the configuration or start the server is surfaced as
a `MojoExecutionException`.

## Getting Started

### Prerequisites

- Java 17 or a compatible newer Java runtime, matching the plugin's compiler
  release.
- Apache Maven with access to this plugin and its transitive dependencies.
- A Maven project with a valid `pom.xml` and a project base directory.
- A readable MCP configuration file for the Machai `PropertiesConfigurator`.
- An MCP-compatible HTTP client and any credentials or AI-provider properties
  required by the configured Machai server and tools.

### Basic usage

Run the stateless endpoint using the plugin's Maven coordinates:

```shell
mvn org.machanism.machai:mcp-server-maven-plugin:1.5.1-SNAPSHOT:stateless -Dmcp.port=8080 -Dmcp.config=mcp.properties
```

For streamable HTTP, use the `streamable` goal instead:

```shell
mvn org.machanism.machai:mcp-server-maven-plugin:1.5.1-SNAPSHOT:streamable -Dmcp.port=8080 -Dmcp.config=mcp.properties
```

The examples use the current version inherited from the parent in `pom.xml`,
`1.5.1-SNAPSHOT`, and work as single-line commands on Windows as well as other
platforms. Build and install this snapshot locally, or configure a repository
that provides it, before invoking these commands. For a published release,
replace the version with the version available from Maven Central. The port must
be provided. The configuration file must be accepted by the Machai MCP server
configuration loader; `mcp.config` defaults to `mcp.properties`, so it can be
omitted when that default file is available.

### Typical workflow

1. Prepare an MCP configuration file and resolve the plugin in the Maven project.
2. Choose `stateless` or `streamable` according to the transport expected by the
   MCP client.
3. Supply `mcp.port`, set `mcp.config` if not using the default file, and configure
   any `params` values in the plugin configuration in `pom.xml`.
4. Run the aggregator goal from the desired project or reactor root; it uses the
   Maven project metadata and base directory to configure one server.
5. Connect an MCP HTTP client to the selected endpoint and use the configured
   tools.
6. Invoke `stop_mcp_server` when the server is no longer needed; it returns an
   acknowledgement and then performs a delayed process exit.

## Configuration

The following parameters are injected by Maven into both Mojos. Parameters without
a Maven property can be supplied in the plugin configuration in `pom.xml`. Both
goals are aggregator goals and are intended to run once for the selected project
or reactor, rather than once for every module.

| Parameter | Maven property | Description | Default |
| --- | --- | --- | --- |
| `basedir` | — | Maven module base directory passed to the MCP server as its project directory. | `${basedir}`; required |
| `project` | — | Read-only `MavenProject` that supplies the project name and version used to create the server. | `${project}`; read-only |
| `port` | `mcp.port` | HTTP port on which the selected MCP server listens. | No default; required |
| `configFile` | `mcp.config` | File whose absolute path is passed to `McpServer.getConfigurator(...)` to load server configuration and tool settings. | `mcp.properties` |
| `params` | — | Map of additional key/value pairs copied to JVM system properties only when the property is not already set; null values are ignored. | No default |

When `mcp.config` is omitted, Maven supplies the `mcp.properties` default. The
plugin passes the injected file's absolute path to the configuration loader;
provide `mcp.config` when the configuration file is elsewhere. Existing JVM system
properties take precedence over values in `params`, and null parameter values are
not applied. Keep configuration and credentials out of source control where
possible, and pass sensitive values through an appropriate secured Maven or
runtime mechanism.

## Function Tools

The lifecycle function tool gives an MCP client a way to request shutdown of the
server process. `MCPServerTools` is annotated with
`@SupportedFor(McpServer.class)`, so the tool is supported for `McpServer`.

### `stop_mcp_server`

`stop_mcp_server` is supported for `McpServer` via
`@SupportedFor(McpServer.class)`. It accepts the optional integer parameter
`exit_code`, which defaults to `0`, and immediately returns
`MCP server shutdown initiated.` It logs the requested exit code, starts a
background shutdown task, waits one second, records usage statistics, and exits
the JVM with that code. Use it only when the entire hosting process should end:
it does not merely close the HTTP endpoint, and can terminate the Maven process.
It does not request confirmation. If the delay is interrupted, the interruption
is logged and the shutdown thread's interrupt status is restored before shutdown
continues.

## Resources

- [Machai platform](https://machai.machanism.org/)
- [Plugin GitHub repository](https://github.com/machanism-org/mcp-server-maven-plugin)
- [Machai GitHub repository](https://github.com/machanism-org/machai)
- [Maven Central artifact](https://central.sonatype.com/artifact/org.machanism.machai/mcp-server-maven-plugin)
- [Bindex metadata](https://raw.githubusercontent.com/machanism-org/mcp-server-maven-plugin/refs/heads/main/bindex.json)
- [Apache Maven documentation](https://maven.apache.org/guides/)
