# Authentication Project in MISP

Adversaries can abuse the current distribution model in MISP especially if a MISP instance is compromised or abused by malicious instances. Usually MISP communities rely on trusted partners to provide, distribute and update events among the community. 

The project objective is provide a mechanism to **authenticate organisations**, **ensure the integrity of MISP events** from the authenticated organizations and provide a minimal authenticated **historical log of MISP events**.

The authentication of MISP organizations can also support other services like scoring and trust evaluation. 
  
# Challenges 

- MISP events can be filtered and updated by other MISP instances (e.g. regexp filtering).
- MISP events evolve based on the feedback from other MISP organizations (e.g. proposals).
- MISP organization are created autonomously and independently relying on a simple UUID assignment.
- MISP communities often rely on their own infrastructure or/and processes for assigning trust.

## (1) Validation and authentication services to ensure trust of organizations

A validation and authentication services should be provided by default in default MISP configuration to
support new users a way to trust the information they received from other MISP instances or feeds.

The services should be also open source and allowing any private communities to build their own validation infrastructure. A MISP instance can connect to one or more services to validate and authenticate a MISP organization.

The existing PGP key infrastructure used by MISP users should be used.

## (2) Signature and authentication of MISP events

A method should be included to support the signing of MISP events and especially the attributes to ensure a minimal integrity published by validated and authenticated MISP organizations as performed in (1).

## (3) Historical audit trail of MISP events 

When a MISP event is updated, the signatures must be kept to ensure an audit trail of what was been updated and contributed over time.



  