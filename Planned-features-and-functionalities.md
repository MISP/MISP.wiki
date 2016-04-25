# Ongoing features (in alpha and coding phase)

 - Import modules (just like the expansion modules) to import other format into MISP (e.g. Cuckoo reports, FireEye export,...)
    - The import modules will be part of the https://github.com/MISP/misp-modules as specific type.
    - Design foreseen input via Base64 encoded strings, then processed within the MISP modules and sent back to MISP as attributes (like the expansion modules) or as a full-featured MISP event.

~~~~
{"attributes":[
{
"value": "",
"type":"",
"category":"",
"comment": "",
"to_ids":"",
"data":""
}]}

if only a value is set, it's going to the free-text import.

For the future misp-objects integration format will be:

{"attributes":[],
"objects":[
{
  "name":"",
  "_other_meta_fields_":"",
  "attributes":[]
}
]
}
~~~~

 - default white-list (or warning-list) of network indicators
    - Many network indicators can be contributed but could include false-positive.
    - A warning-list of indicators can be built from Passive DNS and/or Alexa top site to inform a contributor about potential false-positive.

# long-term feature (very early design phase)

## Scoring and TTL

 - Scoring of the attributes lifetime based on sighting and initial contributor value.
 - A list of default lifetime should be provided within MISP to help the user to start from scratch without to worry about to create it in the first place.

## Statistical analysis of feeds and server

 - Maybe something similar to https://github.com/mlsecproject/tiq-test "Dataviz and Statistical Analysis of Threat Intelligence Indicator feeds"