The DeviceProviders library is what really powers this high-level device library. It's a much more low-level way for accessing arbitrary devices, but requires knowledge of the device interfaces, types etc. The purpose of this higher level library is to abstract all that away and give you easy intuitive APIs to work with your devices. However if something is missing from the API or you need to create a new device client, understanding how to use the DeviceProviders library is pivotal to doing this. Unfortunately it isn't really a documented library, so here I'll attempt to write down what I've learned working with it.

#Intro
The device providers library is built by Microsoft and source is available here:<br/>
https://github.com/ms-iot/samples/tree/develop/AllJoyn/Platform/DeviceProviders

You can get the DeviceProviders nuget package here:
https://www.nuget.org/packages/dotMorten.AllJoyn.DeviceProviders/<br/>
Note that I maintain this nuget package [since Microsoft isn't doing this](https://github.com/ms-iot/samples/issues/158#issuecomment-220154779).

When referencing the AllJoynClientLib, this nuget package is automatically pulled in for you though.

#TODO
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

Debugging
   - Debug AllJoynClientLib all the way into DeviceProviders by using this branch: https://github.com/dotMorten/AllJoynClientLib/tree/DebugDeviceProviders (remember to pull submodule)