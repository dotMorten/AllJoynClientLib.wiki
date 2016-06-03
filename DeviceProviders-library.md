TODO

Notes on what to cover here:

Interfaces:
   - understanding introspection xml
   - interfaces are optional - members on an interface are not. 
   - Getting an interface (including helper class on DeviceClient)
   - Getting members of an interface
   - Invoking members (including using provided helper extension methods)

Arguments: 
   - parameters that are Dictionaries must always be specified as `IDictionary<object,object>` (even if it's for instance a `<string,string>` dictionary
   - parameters that are arrays must always be `IList<object>` (even if it's for instance a `string` array)
   - null strings aren't handled unfortunately. Use `string.Empty`. Currently no way to send a null string.

