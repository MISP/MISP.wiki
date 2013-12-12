The most important thing to know is that there are no fixed guidelines in term
of information sharing: as the threats evolve all the time, the response has to
do the same.
An event or attribute can be useless in one case and key in an other, or become
key later on.


Events *not* to share
---------------------

- false positives: events have to be cross-checked to avoid polluting the database
- private informations from other organisations received under NDA
- too generic information (such as clients infected by a common malware) it they
  are not doing anything else
- OSINT information if it has already been encoded

Events to share
---------------

- everything as long as you find it in your consistuency
- Security events (successful or not) happening in your infrastructure, if they are targeted 
- OSINT information if it has not already been encoded

Most relevant attributes
------------------------

The more attributes, the better.

Still, we would sort the network attributes by importance this way:
- remote IPs
- domains
- email addresses (faked of not)
- URLs
- user agent

And for the malwares:
- samples (sample itself or md5, sha1 and sha256 hashes)
- filenames and filesystem paths
- mutexes, all uniq identifiers


Attributes not to share
-----------------------

- information that identify an individual (except is they are relevant to the case)
- too generic information: is the malware is using 8.8.8.8 as a dns resolver,
  it is probably irrelevant