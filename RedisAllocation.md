# Redis database

### CakeResque
Description: CakePHP plugin for Resque, a library for creating background jobs that can be processed offline later

Database Number: 0

Namesapce: resque

### PHP Session Handler
Description: To improve performance in a production instance of MISP with multiple users and APIs, sessions should be handled by Redis

Database Number: 0

Namespace: PHPREDIS_SESSION

Comment: Disabled by default

### ZeroMQ
Description: ZeroMQ is a message broker and concurrency framework

Database Number: 1

Namespace: mispq

Comment: Disabled by default

### Warning Lists
Description: Used to inform users of MISP about potential false-positives or other information in indicators

Database Number: 13

Namespace: misp:wlc

### Feed Cache
Description: Caches values from feeds for use in correlations

Database Number: 13

Namespace: misp:feed_cache
