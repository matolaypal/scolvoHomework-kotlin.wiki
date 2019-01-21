**Short description:**

The application receives two maps as input. The first called 'client' and there's no rule what refer to it (therefore isn't in this test plan scope). The second is 'address' (what will process as data attribute of Address class) what has 'PostalCode' and 'City' as mandatory and 'Address' as optional keys.

**Note for NULL value cases:**
It's no sense to check (even if it's compiled to Java) because Kotlin has nullable and non-null types and currently the application working with the second types. So, it can't happen that null value assigned any of the map keys. (It can be a different case if input provided as e.g.: JSON message.)


###### INPUT DATA
```
{"addressIds":[100,200]}
{"PostalCode":"1000", "City":"Bp", "Address":"Géza utca 5"}
```
###### EXCPECTED OUTPUT
```
"1000 Bp, Géza utca 5"
```
###### OR (IF ADDRESS ISN'T PRESENT)
```
"1000 Bp"
```
## Address
Create model from input maps. It has two attribute:
* client: HashMap<String, Int[]>
* data: HashMap<String, String>

## AddressService
It is an interface what has to retrieve address as string. It has two method:
* getStingAddressData(adr: Address) return String
* validateAddressData(adr: Address) return Boolean

###### (FOR MORE INFORMATION CHECK THE CODE DOCUMENTATION)

### getStringAddress
Get string data from an Address object data attribute. Or get empty string if validation failed.

Cases:
* when data right
  * Excpected: full string
* when Address missing
  * Excpected: short string
* when PostalCode invalid
  * Excpected: empty string

### validateAddress
Validate data attribute of an Address object.

Cases:
* when data right
  * Excpected: Boolean true

* when PostalCode not exist
  * Excpected: MissingArgument exception

* when PostalCode empty
  * Excpected: InvalidArgument exception

* when PostalCode invalid
  * Excpected: Boolean false

* when City not exist
  * Excpected: MissingArgument exception

* when City empty
  * Excpected: InvalidArgument exception