# Redis database

## CakeResque
Description: CakePHP plugin for Resque, a library for creating background jobs that can be processed offline later 

Database Number: 0

Namesapce: resque

Reference: https://github.com/wa0x6e/Cake-Resque

## PHP Session Handler
Description: To improve performance in a production instance of MISP with multiple users and APIs, sessions should be handled by Redis.

Database Number: 0

Namespace: PHPREDIS_SESSION

Reference: https://www.circl.lu/doc/misp/faq/#i-have-many-users-or-api-accesses-whats-the-best-php-session-handler

Comment: Disabled by default

## ZeroMQ
Description: ZeroMQ is a message broker and concurrency framework (https://github.com/zeromq/)

Database Number: 1

Namespace: mispq

Reference: https://www.circl.lu/doc/misp/misp-zmq/#misp-zeromqh#L1693

Comment: Disabled by default

## Warning lists
Description: Used to inform users of MISP about potential false-positives or other information in indicators

Database Number: 13

Namespace: misp:wlc

Reference: https://www.circl.lu/doc/misp/warninglists/#misp-warninglists

## Feed cache
Description: Caches values from feeds for use in correlations

Database Number: 13

Namespace: misp:feed_cache

Reference: https://www.circl.lu/doc/misp/managing-feeds/#caching-feeds

## IP and Auth Key usage logging
Description: Logging of user and auth key usage IP addresses

Database Number: 13

Namespace: misp:authkey_usage, authkey_last_usage, misp:ip_user, misp:user_ip
