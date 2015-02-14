First, a [SWORD Service]() has to be deployed and configured. See <https://github.com/slub/sword-fedora> on how to do this. Second, the Qucosa METS File Handler has to installed and registered with the SWORD Server. See <https://github.com/qucosa/qucosa-sword-filehandler>. Now [Qucosa Media Type](http://github.com/qucosa/qucosa-sword-filehandler/wiki/Qucosa-Media-Type) and its protocols can be used.

### Content Negotiation and File Handler Resolution

To handle certain media the SWORD server has to find and utilize the proper file-handler implementation. SWORD does not support [HTTP Content Negotiation](http://en.wikipedia.org/wiki/Content_negotiation) based on the request media-type. It does, however, select a file-handler based on the request media-type and (if present) the value of the X-Packaging header field. This mechanism is referred to as [Package Support](http://www.swordapp.org/docs/sword-profile-1.3.html#a.1).

The Qucosa File Handler only registers for the media-type `application/vnd.qucosa.mets+xml` and no packaging: <https://github.com/qucosa/qucosa-sword-filehandler/blob/master/src/main/java/org/purl/sword/server/fedora/fileHandlers/QucosaMETSFileHandler.java#L62>

This options get queried in the File Handler resolution process if the File Handler class is registered in the `properties.xml` configuration file:
```XML
<file_handlers>
   <handler class="org.purl.sword.server.fedora.fileHandlers.QucosaMETSFileHandler"/>
</file_handlers>
```

### Disclaimer
Yes, this is an old fashioned way to do this sort of thing. In post Java 5 code you might use Java's [Service Provider API](http://www.developer.com/java/article.php/3848881/Service-Provider-Interface-Creating-Extensible-Java-Applications.htm) instead. But the original SWORD server coding dates further back.