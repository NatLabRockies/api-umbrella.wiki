A production api-umbrella deployment is made up of three types of nodes:
* api-umbrella-router (including a gatekeeper and optionally a static website and/or admin portal)
* MongoDB nodes for storing configuration and operational data
* ElasticSearch for gathering usage analytics