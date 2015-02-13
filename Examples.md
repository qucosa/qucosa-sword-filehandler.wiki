### Requesting the Service Document

After installing Qucosa SWORD File Handler and connecting it to a Fedora Commons 3 repository, you should be able to ask for the configured SWORD service document. Assuming a Fedora user `sword` with password `sword` requesting the service document can be done via `curl` similar to this:

```
$ curl -i -usword:sword http://fedora.dev:8080/sword/servicedocument
```

This should then output the service document. Here an example of the standard configuration of <https://github.com/qucosa/qucosa-vagrant>:

```
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Content-Type: application/atomsvc+xml;charset=UTF-8
Transfer-Encoding: chunked
Date: Fri, 13 Feb 2015 13:34:06 GMT

<?xml version="1.0" encoding="UTF-8"?>
<app:service xmlns:app="http://www.w3.org/2007/app" xmlns:atom="http://www.w3.org/2005/Atom" xmlns:dcterms="http://purl.org/dc/terms/" xmlns:sword="http://purl.org/net/sword/">
   <sword:version>1.3</sword:version>
   <sword:verbose>true</sword:verbose>
   <sword:noOp>true</sword:noOp>
   <app:workspace>
      <atom:title type="text">Fedora SWORD Workspace</atom:title>
      <app:collection href="http://qucosa.app.dev/sword/qucosa:all">
         <atom:title type="text">Qucosa General Collection</atom:title>
         <app:accept>application/vnd.qucosa.mets+xml</app:accept>
         <sword:acceptPackaging q="0.9">http://www.loc.gov/METS/</sword:acceptPackaging>
         <sword:collectionPolicy>This collection accepts any deposit on behalf of the `sword` user</sword:collectionPolicy>
         <dcterms:abstract>This is a collection of all Qucosa objects</dcterms:abstract>
         <sword:mediation>true</sword:mediation>
         <sword:treatment>Preservation actions may occur on submited deposits</sword:treatment>
      </app:collection>
   </app:workspace>
</app:service>
```