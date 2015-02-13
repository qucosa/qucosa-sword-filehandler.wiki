### What is the Qucosa SWORD File Handler?

The Qucosa SWORD File Handler provides a new media-type `application/vnd.qucosa.mets+xml` and a set of SWORD collections and entries to control [Fedora 3](https://github.com/fcrepo3/fcrepo) object properties. It extends the ingesting mechanism of the [Fedora 3 SWORD implementation](https://github.com/slub/sword-fedora) provided by [SLUB](https://github.com/slub).

### What is SWORD?

SWORD is a lightweight protocol for depositing content from one location to another. It stands for Simple Web-service Offering Repository Deposit and is a profile of the [Atom Publishing Protocol](https://tools.ietf.org/html/rfc5023) (known as APP or ATOMPUB).

The [SWORD protocol](http://swordapp.org/) provides AtomPub semantics for ingesting resources into repositories, such as Package Support and Nested Service Description. What media and media formats are supported is determined by mime-type and Packaging Header. The argument goes that the media-type alone is not sufficient for the service to determine how to handle a particular submission. That's why SWORD defines the packaging handling mechanism, which in turn lead to re-inventing the Content Negotiation mechanism that is defined in HTTP already, using just media types.

> This is not called "format negotiation" because the alternate representations may be of the same media type, but use different capabilities of that type, be in different languages, etc.

SWORD defines an HTTP protocol implementation to post content for deposit in repositories. A SWORD service document defines collections and acceptable media-types for this collections. Given a client posts content of an accepted media type the receiving repository service should know how to handle that content. The SWORD service implementation - an actual fork of <http://sourceforge.net/projects/sword-app> - supports an extensible set of file handlers to handle particular media-types (and package formats).

* Learn more about how SWORD works: <http://swordapp.org/about>

### Why a custom media type?

The [Qucosa Repository Project](https://github.com/qucosa) uses a [Fedora Repository](http://fedorarepository.org/) and several auxiliary services. However, Fedora's data model is not restricting the form of digital assets or how their content is created and updated. That's totally application specific.

> A media-type is a contract between an API and its clients. 

The [Qucosa Media Type](http://github.com/qucosa/qucosa-sword-filehandler/wiki/Qucosa-Media-Type) defines a vendor specific *data format and protocol* for the Qucosa Repository that is understood and implemented by the Qucosa SWORD File Handler.

* Learn more about Media Types and their role in API design:
  * <http://stackoverflow.com/questions/880881/rest-media-type-explosion>
  * <http://www.infoq.com/presentations/robinson-restful-enterprise>