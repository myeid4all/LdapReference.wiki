Welcome to the LdapReference wiki!

## LDAP - LightWeight Directory Access Protocol

### Entries
An LDAP entry is a collection of information about an entity. Each entry consists of three primary components: a distinguished name, a collection of attributes, and a collection of object classes.

### DN - Distinguished Name & RDN - Relative Distinguished Names
Uniquely identifies that entry and its position in the directory information tree (DIT) hierarchy. The DN of an LDAP entry is much like the path to a file on a filesystem

Each RDN is comprised of one or more (usually just one) attribute-value pairs. For example, “uid=john.doe” represents an RDN comprised of an attribute named “uid” with a value of “john.doe”. If an RDN has multiple attribute-value pairs, they are separated by plus signs, like “givenName=John+sn=Doe”. For example, the RDN “cn=John Doe+telephoneNumber=+1 123-456-7890” has a “cn” value of “John Doe” and a “telephoneNumber” value of “+1 123-456-7890”. RDNs with multiple name-value pairs are called multivalued RDNs, and they are primarily used for cases in which it is not possible to guarantee that an RDN with a single component could be unique among entries at a given level of the hierarchy

### Attributes
Attributes hold the data for an entry. Each attribute has an attribute type, zero or more attribute options, and a set of values that comprise the actual data. All attribute types must have an object identifier (OID) and zero or more names that can be used to reference attributes of that type. Attribute types may also indicate whether an attribute is allowed to have multiple values in the same entry, and whether the attribute is intended for holding user data (a user attribute) or is used for the operation of the server (an operational attribute).

### Object Classes
Object classes are schema elements that specify collections of attribute types that may be related to a particular type of object, process, or other entity. Every entry has a structural object class, which indicates what kind of object an entry represents (e.g., whether it is information about a person, a group, a device, a service, etc.), and may also have zero or more auxiliary object classes that suggest additional characteristics for that entry

### Object Identifiers (OIDs)
An object identifier (OID) is a string that is used to uniquely identify various elements in the LDAP protocol, as well as in other areas throughout computing. OIDs consist of a sequence of numbers separated by periods (e.g., “1.2.840.113556.1.4.473” is the OID that represents the server-side sort request control).

### Search Filters
Search filters are used to define criteria for identifying entries that contain certain kinds of information. 
  * Presence filters
  * Equality filters
  * Substring filters 
  * Greater-or-equal / Less-or-equal
  * Approximate match
  * Extensible match
  * AND / OR / NOT filters 

### LDAP URLs
An LDAP URL encapsulates a number of pieces of information that may be used to reference a directory server, a specific entry in a directory server, or search criteria to identify matching entries within a directory server

### Controls
A control is a piece of information that can be included in an LDAP request or response to provide additional information about that request or response, or to change the way that it should be interpreted by the server (in the case of a request) or client (in the case of a response). For example, the server-side sort request control can be included in a search request to indicate that the server should sort the matching entries in a particular way before sending them to the client.

LDAP controls have three elements:
  * An object identifier (OID)  (Required)
  * A criticality - True / False
  * An optional value

### Operations
   * Bind - Authenticate a user and change the identity of the client connection.
   * Search - Retrieve entries that match a given set of criteria.
      * The search base DN - his specifies the base of the subtree in which the search is to be constrained. This must be provided, but it may be the null DN.
      *  The search scope - This specifies the portion of the target subtree that should be considered
        * baseObject (often referred to as “base”): Indicates that only the entry specified as the search base should be considered. None of its subordinates will be considered
        * singleLevel (often referred to as “one”): Indicates that only the immediate children of the entry specified as the search base should be considered.
        * wholeSubtree (often referred to as “sub”): Indicates that the entry specified as the search base, and all of its subordinates to any depth, should be considered
        * subordinateSubtree (often referred to as “subordinates”): Indicates that the entry specified by the search base should not be considered, but all of its subordinates to any depth should be considered
      *  Alias dereferencing behavior, which indicates how the server should treat any aliases encountered while processing the search
      *  Size limit for the search. This specifies the maximum number of entries that should be returned from the search. A value of zero indicates no limit
      * time limit for the search. This specifies the maximum length of time, in seconds, that the server should spend processing the search
      * A typesOnly flag. If this is given a value of true, then it indicates that entries that match the search criteria should be returned containing only the attribute descriptions for the attributes contained in that entry but should not include the values for those attributes
      * Filter for the search. This specifies criteria to use to identify which entries within the scope should be returned

   * Compare - Determine whether a specified entry has a particular attribute value.
   * Unbind - Close the connection to the directory server.
   * Add / Delete / Modify - entry in the directory.
   * Modify DN - Change the DN of an entry in the directory.

### LDAP URLs
An LDAP URL is a string that can be used to encapsulate the address and port of a directory server, the DN of an entry within that server, or the criteria for performing a search within that serve

`ldap://ds.example.com:389 — This LDAP URL includes the scheme, address, and port.`

`ldap://ds.example.com:389/dc=example,dc=com — This LDAP URL includes the scheme, an explicit address and port, and a target entry DN of dc=example,dc=com.`

`ldap://ds.example.com:389/dc=example,dc=com?givenName,sn,cn?sub?(uid=john.doe) — This LDAP URL provides a full set of search criteria and includes the scheme, an explicit address and port, a base DN of dc=example,dc=com, a requested attribute list containing givenName, sn, and cn attributes, a wholeSubtree scope, and a filter of (uid=john.doe).`