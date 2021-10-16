Taking advantage of the framework's processing as defined in the above section is very easy - you need only assign the framework's handler as the callback in your *Actions.xml* and *MenuItems.xml* file. For the *Actions.xml*, simply set **executeAction** as the *CallbackMethod* for each action.
```
<Actions>
	<Action id="sendPowerOnCommand" uiPath="DeviceActions" deviceFilter="self">
		<Name>Power On</Name>
		<CallbackMethod>executeAction</CallbackMethod>
	</Action>
</Actions>
```
The framework also provides some built-in functionality for the MenuItems.xml handling, but you must still provide the UI elements. For example, in the following snippet there is no need to implement the *toggleDebugEnabled* routine as it is provided out-of-the-box.
```
<MenuItems>
    <MenuItem id="toggleDebug">
		<Name>Toggle Debugging On/Off</Name>
		<CallbackMethod>toggleDebugEnabled</CallbackMethod>
	</MenuItem>
</MenuItems>
```
For a complete list of available menu items, please see the Wiki.