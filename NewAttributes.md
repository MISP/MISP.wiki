# New categories to be added in 2.4.57

* ```Support Tool``` - description "Tools supporting analysis or detection of the event" 
   * link, text, attachment and comment  https://github.com/MISP/MISP/issues/1108#issuecomment-255714874
* ```Social Network``` - description "Social networks and platforms"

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
*  Category: "Social Network" ```github-organization``` flag ids:no
*  Category: "Social Network" ```jabber-id``` flag ids:no
*  Category: "Social Network" ```email``` flag ids:no    - email-src/email-dst?


All "other" types are mainly there for the misp-object release. 