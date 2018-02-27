# 28th February 2018

![SIOC 1.36 Changes](https://github.com/rdfs-org/rdfs.org/blob/master/sioc/spec/img/sioc136changes.png)

## Adding new properties

The following properties have been added:

* **sioc:delivered_at**: When this [Item] was delivered, in ISO 8601 format.
* **sioc:discussion_of**: The Item that this discussion (sioc:Forum, sioc:Thread, sioct:WikiArticle, foaf:Document, etc.) is about. Inverse of has_discussion.
* **sioc:generator**: A URI for the application used to generate this Item (e.g. the URI of a mobile or desktop app such as Tweetdeck).
* **sioc:likes**: Used to indicate some form of endorsement by a UserAccount or Agent of an Item, Container, Space, UserAccount, etc. This provides a lightweight option to denote who liked what. For a fuller description of the like action/activity with associated dates and more, use the [Like](https://www.w3.org/TR/activitystreams-vocabulary/#dfn-like) Activity Type in ActivityStreams or the [LikeAction](http://schema.org/LikeAction) in schema.org.
* **sioc:mentions**: Refers to a UserAccount that a particular Item mentions.
* **sioc:read_at**: When this [Item] was read, in ISO 8601 format.
* **sioc:respond_to**: For the reply-to address set in email messages, IMs, etc. The property name was chosen to avoid confusion with has_reply/reply_of (the reply graph).
* **sioc:shared_by**: For shared Items where there is a certain creator_of and an intermediary who shares or forwards it (e.g. as a sibling Item with a modified date). For a fuller description of the share activity/action, use the [Announce](https://www.w3.org/TR/activitystreams-vocabulary/#dfn-announce) Activity Type in ActivityStreams or the [ShareAction](http://schema.org/ShareAction) in schema.org.

## Changing the domain (rdfs:domain) and range (rdfs:range) of existing properties

The domain and / or range following properties have been edited:

* **sioc:has_host**: Changed domain to sioc:Container
* **sioc:has_modifier**: Removed domain
* **sioc:host_of**: Changed range to sioc:Container
* **sioc:ip_address**: Removed domain
* **sioc:modifier_of**: Removed range

## Internal mappings

The following mappings have been defined:

* **sioc:has_discussion**: Defined as the inverse of new property sioc:discussion_of
* **sioc:has_host**: Defined as a subproperty of sioc:has_space
* **sioc:has_moderator**: Defined as the inverse of existing property sioc:moderator_of (this was missing in error)
* **sioc:host_of**: Defined as a subproperty of sioc:space_of

## Mappings with other vocabularies

As a way to improve the mappings with existing vocabularies, the following changes have been committed:

* **sioc:container_of**: Defined as a subproperty of dcterms:hasPart
* **sioc:has_container**: Defined as a subproperty of dcterms:partOf
* **sioc:has_parent**: Defined as a subproperty of dcterms:partOf
* **sioc:has_space**: Defined as a subproperty of dcterms:partOf
* **sioc:parent_of**: Defined as a subproperty of dcterms:hasPart
* **sioc:space_of**: Defined as a subproperty of dcterms:hasPart