Developers and project managers may decide to integrate custom code and/or extend the API Umbrella codebase. This document outlines varios strategies for extending API Umbrella, including risks and benefits for each strategy.

## Strategies
### API Umbrella Web API
The API Umbrella Web project has a [REST API](http://apiumbrella.io/docs/admin-api/), allowing access to core features. The REST API, being versioned, is relatively stable, and should be a first consideration an integration option.

#### Considerations
* Stable, versioned API
* Written in Ruby/Rails

### API Umbrella Gatekeeper
The API Umbrella Gatekeeper is built using Node.js. It may be possible to extend the functionality using [connect middleware](https://github.com/senchalabs/connect).

### Considerations
* Written in JavaScript
* Connect middleware
* Web API uses Gatekeeper to run configuration, etc

### API Umbrella Redis database
Configuration settings are ultimately stored in the Redis database, after being processed by the API Umbrella Gatekeeper. It may be possible to write custom code that interacts directly with the Redis database.

#### Considerations
* Configurations end up in database, so may be able to write them via other means than Gatekeeper