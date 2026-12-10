# Database read replica

BEdita can send read queries of `GET` requests to a read replica, and keep everything else on the primary database. Without a replica configured, nothing changes.

## How it works

- **Read requests** (`GET`, `HEAD`, `OPTIONS`) read lists, objects, relations, trees and the other hot paths from the replica.
- **Write requests** (any other method) run every query on the primary. `PrimaryDatabaseMiddleware` does this at the start of the request.
- **Sticky primary.** Once a process has written anything, all its later reads go to the primary. Reads inside a transaction always go to the primary. A request never reads its own writes from a lagging replica.
- **Fallback on misses.** Lookups that may miss on a lagging replica run again on the primary when the record isn't found. Examples are an object by id, a folder path, a stream download, `/auth/user` and thumbnails. After a miss, the rest of the request runs on the primary.
- **What stays on the primary:** cached queries, permissions, object types and other model metadata, the async job queue, and reads made by save rules and behaviors.

## Configuration

Add a `read` block to the datasource in `config/app_local.php`. Its keys override the shared ones for read queries:

```php
'Datasources' => [
    'default' => [
        'className' => 'BEdita\Core\Database\Connection',
        'driver' => 'Cake\Database\Driver\Mysql',
        'host' => 'primary.example.com',
        // ... shared settings ...
        'read' => [
            'host' => 'replica.example.com',
        ],
    ],
],
```

- **`className` must be `BEdita\Core\Database\Connection`** (or a subclass). BEdita refuses to start if a datasource has `read` or `write` keys with another class. The one exception is Cake's own `Cake\Database\Connection`, which is replaced automatically. That happens when the datasource is set with a `url` (for example `DATABASE_URL`, used by the Docker image), because the DSN resets `className` to Cake's.
- **The merge is shallow.** Any shared key missing from `read` is inherited, including `username`, `password`, `timezone`, `encoding` and `init`.
  - If the replica uses its own, less privileged user, make sure the shared `init` statements can run on it. Otherwise, override `init` in `read`.
  - A `read.flags` array **replaces** the shared `flags` instead of merging with them. Repeat any flag the replica also needs. An example is `PDO::MYSQL_ATTR_INIT_COMMAND => 'SET NAMES utf8mb4'` on servers with `skip-character-set-client-handshake`.
- **A separate `async_jobs` datasource** must use the same `className`. Otherwise, writes on it don't send the process's later reads to the primary.

## Operations

- **The replica is required for reads.** If it's down or unreachable, every `GET` fails. There's no automatic failover to the primary. Monitor the replica's availability and its replication state. A replica that stops replicating keeps serving stale data with no error.
- **`/status`** reports `environment: error` when the replica can't be reached. If your load balancer health-checks `/status`, a replica outage takes the API out of the pool, writes included.
- **Lag is visible across requests.** A `GET` right after a `POST`/`PATCH`/`DELETE` is a separate request and may read the replica before the change arrives. A missing record falls back to the primary, but a record that exists on the replica is served as is, even if it's stale. This affects:
  - the resource read right after an update or delete;
  - relationship lists and counts;
  - `whoami`;
  - thumbnails of just-uploaded media.
- **Not-found traffic lands on the primary.** A genuine 404 runs the lookup twice: on the replica, then on the primary. The rest of that request also stays on the primary.
- **PostgreSQL hot standby.** On a standby, the primary's WAL replay can cancel a query that conflicts with it, typically when vacuum removes rows the query can still see. That's an error on a `GET` that would succeed on the primary. Two settings on the standby reduce it:
  - `hot_standby_feedback = on` removes cancellations caused by vacuum cleanup. The cost is possible table bloat on the primary.
  - A higher `max_standby_streaming_delay` (default 30s) lets queries finish before replay resumes. The cost is more replication lag while they run.

## Applications, plugins and commands

- **API applications** get the middleware from `BEdita\API\App\BaseApplication::middleware()`. If your application overrides `middleware()` without calling the parent, add `BEdita\API\Middleware\PrimaryDatabaseMiddleware` first in the queue yourself.
- **CLI commands and jobs** don't go through the middleware. Core helpers they reuse read from the replica until the process's first write. A command that reads data and then writes based on it should call `BEdita\Core\Database\Connection::setSticky(true)` before reading.
- **Your own queries** stay on the primary unless you opt in with `->useReadRole()` on a select. Opt in only when:
  - every input to the query also comes from the replica or from constant data;
  - the result isn't cached.
  
  Wrap lookups that may miss because of lag in `Connection::withPrimaryFallback(fn() => ...)`. The callback must build its queries anew on each call.
- **Raw SQL** through `Connection::execute()` always runs on the primary, and makes the process sticky.

## Long-running workers

The sticky flag lasts for the whole process. PHP-FPM resets it on every request. A runtime that serves many requests from one process would stop using the replica after the first write. Such runtimes aren't supported.
