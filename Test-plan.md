# Unit test plan
**Short description:**

The application recieve two map as imput. The first called 'client' and there's no rule what refer to it (therefore isn't in this test plan scope). The second is 'address' (what will process as data attribute of Address class) what has 'PostalCode' and 'City' as mandatory and 'Address' as optional keys.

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
* whenDataIsRight
  * Excpected: full string
* whenAddressMissing
  * Excpected: short string
* whenPostalCodeIsInvalid
  * Excpected: empty string

### validateAddress
Validate data attribute of an Address object.

Cases:
* whenDataIsRight
  * Excpected: Boolean true

* whenPostalCodeNotExist
  * Excpected: MissingArgument exception

* whenPostalCodeEmpty
  * Excpected: InvalidArgument exception

* whenPostalCodeInvalid
  * Excpected: Boolean false

* whenCityNotExist
  * Excpected: MissingArgument exception

* whenCityEmpty
  * Excpected: InvalidArgument exception