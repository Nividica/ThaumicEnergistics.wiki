## Setup
To use the API, connect a computer to an Essentia Provider. This can be done directly by placing the computer next to the provider, or via modems.  
Once connected you can then access the provider through the peripheral module.  
For example _ep = peripheral.find("EssentiaProvider")_  
Once the provider peripheral is accessed, you are ready to access the essentia storage system.  

[An example program is provided here.](http://pastebin.com/LV7eMMsQ)

## Function List
### help()
**Arguments:** None  
**Returns:** Help object.  
The help object contains the same function calls as the provider object. When called, help about the function is displayed.  

### isOnline()
**Arguments:** None  
**Returns:** Boolean, true if the provider is powered on and connected, false otherwise.  
**Example:**  
_if( ep.isOnline() ) then_  

### getAspects()
**Arguments:** None  
**Returns:** Name and amount of each essentia type stored as a list.  
You will probably want to wrap the result list into a table for easier access.  
**Example:**  
_essTable = {ep.getAspects()}_  
_name1 = essTable[1]_  
_amount1 = essTable[2]_  
_name2 = essTable[3]_  
_amount2 = essTable[4]_  

### getAmount()
**Arguments:** AspectName1, AspectName2, etc  
**Returns:** Amount(s) of essentia stored in the system for the specified aspect(s).  
**Example:**  
_ordoAmt = ep.getAmount("ordo")_  
_ordoAmt, metoAmt = ep.getAmount("ordo","meto")_  
_amountTable = {ep.getAmount("aqua","ignis","ordo","herba","bestia")}_  

### registerAsWatcher()
**Arguments:** (optional)AspectName1, AspectName2, etc  
**Returns:** Boolean, true if registered, false otherwise.  
Registers this computer for essentia events. When essentia amounts on the network changes, this computer will receive a notification event.
If aspect arguments are provided, only events for those aspects will be generated. If no arguments are provided, any change will generate an event.  
**Example:**  
_ep.registerAsWatcher()_  
_ep.registerAsWatcher("ordo")_  
_ep.registerAsWatcher("ordo","meto")_  

### unregisterAsWatcher()
**Arguments:** (optional)AspectName1, AspectName2, etc  
**Returns:** Boolean, true if unregistered, false otherwise.
Unregisters this computer for essentia events.
If aspect arguments are provided, only unregister for those aspects. If no arguments are provided, unregister for all.  
**Examples:**
_ep.unregisterAsWatcher()_  
_ep.unregisterAsWatcher("ordo")_  
_ep.unregisterAsWatcher("meto","ordo")_  

## Events
When registered as a watcher, the computer will receive **essentia** events.  
These events come in three types and are differentiated by an ID number.  
To listen for these event you use _os.pullEvent_. 
 
**Example for listening just for essentia events**  
_event = { os.pullEvent("essentia") }_  

**Example for listening for any event**  
_event = { os.pullEvent() }_  
_if ( event[1] == "essentia" ) then_  

###Essentia Change Event
**ID:** 1  
**Arguments:** _string_:Aspect Name, _int_:Change Amount  
The essentia event is generated any time a watched essentia amount changes. For example if you place a vial of Ignis essentia into the Essentia Terminal the following event would be generated:  
_["essentia"][1]["ignis"][8]_  

**Example:**
_event = { os.pullEvent() }_  
_if ( event[1] == "essentia" ) then_  
_if( event[2] == 1 ) then_  
_name = event[3]_  
_change = event[4]_  

###Power Event
**ID:** 2  
**Arguments:** _boolean_:Is Powered  
The power event is generated when the providers power state changes. For example if the provider is disconnected from the network the following event would be generated:  
_["essentia"][2][false]_  

**Example:**
_event = { os.pullEvent() }_  
_if ( event[1] == "essentia" ) then_  
_if( event[2] == 2 ) then_  
_isOnline = event[3]_  

##Detach Event
**ID:** 2  
**Arguments:** None  
The detach event is generated when the computer can no longer communicate with the provider. This can occur if the provider is destroyed, if the ComputerCraft network cable or modem is destroyed, or if the modem is deactivated. In any case, the provider is no longer able to be queried. Example event:  
_["essentia"][3]_  