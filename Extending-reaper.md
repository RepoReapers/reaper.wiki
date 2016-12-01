# Extending `reaper`

In this article, the process of extending `reaper` to add support for the analysis of repositories in a currently unsupported programming language is described. We will use JavaScript as the programming language to add support for.

# Dimensions

`reaper` measures eight attributes about each repository. These attributes are architecture, community, continuous integration, documentation, history, issues, license, and unit testing. The first step is identifying the attributes that are dependent on the source code contained within a repository. Five of the eight attributes (architecture, continuous integration, documentation, license, and unit testing) depend on the source code. However, only three of the five attributes (architecture, documentation, and unit testing) depend on the programming language used in the development of the source code.

In the subsections that follow, the process of modifying the implementation of the attributes in `reaper` is described.

## Architecture

## Documentation

## Unit Testing
