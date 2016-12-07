# New categories to be added in 2.4.57

* ```Support Tool``` - description "Tools supporting analysis or detection of the event" 
   * link, text, attachment and comment  https://github.com/MISP/MISP/issues/1108#issuecomment-255714874
* ```Social Network``` - description "Social networks and platforms"
* ```Passenger Information``` - description "Air Passenger Name Record and Information"

# New attributes to be added in 2.4.57

*  Category: "Attribution" ```dns-soa-email``` - flag ids:no https://github.com/MISP/MISP/issues/1357
*  Category: "Other" ```size-in-bytes``` - long - flag ids:no https://github.com/MISP/MISP/issues/924
*  Category: "Other" ```counter```  - long - flag ids:no https://github.com/MISP/MISP/issues/943
*  Category: "Other" ```datetime``` - - flag ids:no https://github.com/MISP/MISP/issues/921 
*  Category: "Other" ```cpe``` - string (cpe 2.2/2.3 regex) - flag ids:no https://github.com/MISP/MISP/issues/1187
*  Category: "Other" ```port``` - int - flag ids:no https://github.com/MISP/MISP/issues/642
*  Category: "Payload delivery" ```email-dst-display-name``` https://github.com/MISP/MISP/issues/1108
*  Category: "Payload delivery" ```email-src-display-name``` https://github.com/MISP/MISP/issues/1108
*  Category: "Payload delivery" ```email-headers``` https://github.com/MISP/MISP/issues/1108
*  Category: "Payload delivery" ```email-reply-to``` https://github.com/MISP/MISP/issues/460
*  Category: "Payload delivery" ```email-x-mailer``` https://github.com/MISP/MISP/issues/460
*  Category: "Payload delivery" ```email-mime-boundary``` https://github.com/MISP/MISP/issues/460
*  Category: "Payload delivery" ```email-thread-index``` https://github.com/MISP/MISP/issues/460
*  Category: "Payload delivery" ```pehash``` https://github.com/MISP/MISP/issues/460
*  Category: "Social Network" ```github-username``` flag ids:no
*  Category: "Social Network" ```github-repository``` flag ids:no
*  Category: "Social Network" ```github-organisation``` flag ids:no
*  Category: "Social Network" ```jabber-id``` flag ids:no
*  Category: "Social Network" ```email``` flag ids:no    - email-src/email-dst?
*  Category: "Passenger Information" ```first-name``` https://github.com/MISP/MISP/issues/1634
*  Category: "Passenger Information" ```middle-name```
*  Category: "Passenger Information" ```last-name```
*  Category: "Passenger Information" ```date-of-birth```
*  Category: "Passenger Information" ```place-of-birth```
*  Category: "Passenger Information" ```gender```
*  Category: "Passenger Information" ```passport-number```
*  Category: "Passenger Information" ```passport-country```
*  Category: "Passenger Information" ```passport-expiration```
* Category: "Passenger Information" ```redress-number```
* Category: "Passenger Information" ```nationality```
* Category: "Passenger Information" ```visa-number```
* Category: "Passenger Information" ```issue-date-of-the-visa```
* Category: "Passenger Information" ```place-of-issuance-of-the-visa```
* Category: "Passenger Information" ```primary-residence```
* Category: "Passenger Information" ```country-of-residence```
* Category: "Passenger Information" ```special-service-requests```
* Category: "Passenger Information" ```frequent-flyer-number```
* Category: "Passenger Information" ```comments```
* Category: "Passenger Information" ```remarks```
* Category: "Passenger Information" ```travel-details```
* Category: "Passenger Information" ```payment-details```
* Category: "Passenger Information" ```Place/Port of Original Embarkation```
* Category: "Passenger Information" ```Place/Port of Clearance```
* Category: "Passenger Information" ```Place/Port of Onward Foreign Destination```
* Category: "Passenger Information" ```Passenger Name Record Locator Number```

All "other" types are mainly there for the misp-object release. 