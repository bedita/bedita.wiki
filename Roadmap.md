BEdita4 will be release in alpha, beta and RC versions before actual 4.0.0


# ~4.0.0.alpha~ (completed)

The first alpha release of BEdita4 will include:
 - [x] basic endpoints `/auth`, `/objects`, `/users`, `/roles`, `/home`
 - [x] endpoints permissions system
 - [x] some core object types like **users**, **documents**, **locations** and **events**
 - [x] PostgresSQL and SQLite support
 - [x] `/streams` endpoint - file upload
 - [x] `/media` endpoint 
 - [x] basic search


# ~4.0.0.alpha2~ (completed)

The second alpha release of BEdita4 will include:

 * [x] official Docker image with installation instructions + Docker Compose
 * [x] `/relations` endpoint 
 * [x] complete `/object_types` 
 * [x] `/admin` endpoints
 * [x] profile analysis

# ~4.0.0-beta~ (completed)

The first beta release of BEdita4 will include:

 * [x] better support of JSON Schema in properties' modelling
 * [x] initial GraphQL support 
 * [x] core media object types like **images**, **videos**, **audio**
 * [x] internal analytics

# ~4.0.0-beta2~ (completed)

The second beta release of BEdita4 will include:

 * [x] thumbnail generation
 * [x] tree/folder system, and **folder** core objects
 * [x] schema info improvements

# ~4.0.0-RC~ (completed)

The first RC release of BEdita4 will include:

 * [X] oauth2 client authentication
 * [X] annotations
 * [X] translations - i18n
 * [X] folder write operations, ordering & filters
 * [X] application configuration

# 4.0.0

 * Streams refactored to be dependent on and more integrated with objects they are related to
 * Auth tokens stored on DB for session management
 * Checks on uploaded files
 * Handling of deleted users
 * Trashed objects' fields won't collide with new objects

# 4.1.0 

 * categories and tags
 * object versioning/history
 * OpenAPI support
 * objects permissions system
 * objects cache
 * native GraphQL support

# 4.2.0

 * message queue integration (like RabbitMQ)
 * more advanced search (ElasticSearch?)
 * integrated notification system

