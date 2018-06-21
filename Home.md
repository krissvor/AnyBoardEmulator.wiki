## Functions

<dl>
<dt><a href="#initGameState">initGameState()</a></dt>
<dd><p>Init function meant to be utilized by the developer to reach a desired game state</p>
</dd>
<dt><a href="#receiveMessage">receiveMessage(message)</a></dt>
<dd><p>Funtion that recieves messages from the game drivers contained within the iframe of the emulator, and forward the parameters to the appropriate handling function</p>
</dd>
<dt><a href="#clearHyper">clearHyper()</a></dt>
<dd><p>Clears the hyperLogger</p>
</dd>
<dt><a href="#clearEvent">clearEvent()</a></dt>
<dd><p>Clears the evenLogger</p>
</dd>
<dt><a href="#logEvent">logEvent(event)</a></dt>
<dd></dd>
<dt><a href="#hyperLog">hyperLog(data)</a></dt>
<dd><p>Prints message to hyperLogger, replacing functionality of Evothings hyper.log.</p>
</dd>
<dt><a href="#printNewLine">printNewLine(action)</a></dt>
<dd><p>Emulates printing to a printer.</p>
</dd>
<dt><a href="#printFeed">printFeed(action)</a></dt>
<dd><p>Emulates feeding a line to a printer</p>
</dd>
<dt><a href="#printWrite">printWrite(action)</a></dt>
<dd><p>Emulates printing to a printer</p>
</dd>
<dt><a href="#printJustify">printJustify(action)</a></dt>
<dd><p>Sets the alignment of the printer</p>
</dd>
<dt><a href="#printSetSize">printSetSize(action)</a></dt>
<dd><p>Sets the print size of the printer</p>
</dd>
<dt><a href="#handleConnect">handleConnect(action)</a></dt>
<dd><p>Logs connection to event log and loads connected token, receiving connect message from driver</p>
</dd>
<dt><a href="#handleDisConnect">handleDisConnect(action)</a></dt>
<dd><p>Logs disconnect to event log, and loads connected tokens.</p>
</dd>
<dt><a href="#handleVibrate">handleVibrate(action)</a></dt>
<dd><p>Logs to event log when a token has been vibrated</p>
</dd>
<dt><a href="#handleDisplayPattern">handleDisplayPattern(action)</a></dt>
<dd><p>Logs to event log when a token has its display pattern changed and updates current token information if the token is selected in the interface.</p>
</dd>
<dt><a href="#handleLedChange">handleLedChange(action)</a></dt>
<dd><p>Logs to event log when a token has a change to its LED status, as well as updating the user interface</p>
</dd>
<dt><a href="#handleLedOff">handleLedOff(action)</a></dt>
<dd><p>Logs to event log when a tokens led has been switched off, as well as updating the user interface.</p>
</dd>
<dt><a href="#handleLedBlink">handleLedBlink(action)</a></dt>
<dd><p>Logs to event logger when a tokens led is blinking.</p>
</dd>
<dt><a href="#updateCurrentTokenInfo">updateCurrentTokenInfo()</a></dt>
<dd><p>Retrieves currently selected token from the TokenManager. Updates current token information in the user interface, and prepares the token for interaction.</p>
</dd>
<dt><a href="#drawLedPattern">drawLedPattern()</a></dt>
<dd><p>Draws led pattern of current token on canvas in user interface</p>
</dd>
<dt><a href="#setCurrentToken">setCurrentToken(address)</a></dt>
<dd><p>Triggered when a token is selected in the user interface
Sets current token to selected token, so it can be executed user interactions on.
If the user interaction &quot;move token to token&quot; is active, the token that is selected to be moved next to a token will be moved next to this token.</p>
</dd>
<dt><a href="#moveTokenToConstraint">moveTokenToConstraint(address, constraint)</a></dt>
<dd><p>Triggers token-constraint event in driver. Can be given input from code, otherwise address and constraint will be retrieved from user interface.</p>
</dd>
<dt><a href="#toggleMoveTokenToToken">toggleMoveTokenToToken()</a></dt>
<dd><p>Triggered from user interface. Deactivates and activates appropriate buttons.</p>
</dd>
<dt><a href="#moveTokenToToken">moveTokenToToken(movingTokenAddress, toTokenAddress)</a></dt>
<dd><p>Triggers token-token event in driver, simulating moving one token next to another, and logs to event logger.</p>
</dd>
<dt><a href="#tapToken">tapToken(address)</a></dt>
<dd><p>Triggers token event in driver, simulating a token being tapped, and log to event logger.
If no input parameters are given, they will be retrieved from user interface.</p>
</dd>
<dt><a href="#doubleTapToken">doubleTapToken(address)</a></dt>
<dd><p>Triggers token event in driver, simulating a token being double tapped, and logs to event logger.
If no input parameters are given, they will be retrieved from user interface.</p>
</dd>
<dt><a href="#shakeToken">shakeToken(address)</a></dt>
<dd><p>Triggers token event in driver, simulating a token being shaken, and logs to event logger.
If no input parameters are given, they will be retrieved from user interface.</p>
</dd>
<dt><a href="#tiltToken">tiltToken(address)</a></dt>
<dd><p>Triggers token event in driver, simulating a token being tilted, and logs to event logger.
If no input parameters are given, they will be retrieved from user interface.</p>
</dd>
<dt><a href="#rotateToken">rotateToken(direction, address)</a></dt>
<dd><p>Triggers token event in driver, simulating a token being tilted, and logs to event logger.
If no input parameters are given, they will be retrieved from user interface.</p>
</dd>
<dt><a href="#loadConnectedTokens">loadConnectedTokens()</a></dt>
<dd><p>Loads connected tokens from the game implementation and injects them with associated buttons into user interface.</p>
</dd>
</dl>

<a name="initGameState"></a>

## initGameState()
Init function meant to be utilized by the developer to reach a desired game state

**Kind**: global function  
<a name="receiveMessage"></a>

## receiveMessage(message)
Funtion that recieves messages from the game drivers contained within the iframe of the emulator, and forward the parameters to the appropriate handling function

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> | Message containing information regarding which action has been taken on which token, or what should be logged in which logger. |

<a name="clearHyper"></a>

## clearHyper()
Clears the hyperLogger

**Kind**: global function  
<a name="clearEvent"></a>

## clearEvent()
Clears the evenLogger

**Kind**: global function  
<a name="logEvent"></a>

## logEvent(event)
**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| event | <code>string</code> | String to be appended to the eventLogger |

<a name="hyperLog"></a>

## hyperLog(data)
Prints message to hyperLogger, replacing functionality of Evothings hyper.log.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>string</code> | The message that should be logged in the event logger. |

<a name="printNewLine"></a>

## printNewLine(action)
Emulates printing to a printer.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| action | <code>Object</code> | Message from driver containing information regarding which token should be printed to. |

<a name="printFeed"></a>

## printFeed(action)
Emulates feeding a line to a printer

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| action | <code>Object</code> | Message from driver containing information regarding which token should be fed a line. |

<a name="printWrite"></a>

## printWrite(action)
Emulates printing to a printer

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| action | <code>Object</code> | Message from driver containing information regarding which token should be printed to, and what text should be printed. |

<a name="printJustify"></a>

## printJustify(action)
Sets the alignment of the printer

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| action | <code>Object</code> | Message from driver containing information regarding which alignment should be set to which token. |

<a name="printSetSize"></a>

## printSetSize(action)
Sets the print size of the printer

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| action | <code>Object</code> | Message from driver containing information regarding which text size should be set on which token. |

<a name="handleConnect"></a>

## handleConnect(action)
Logs connection to event log and loads connected token, receiving connect message from driver

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| action | <code>Object</code> | Message from driver, containing address of connected token |

<a name="handleDisConnect"></a>

## handleDisConnect(action)
Logs disconnect to event log, and loads connected tokens.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| action | <code>Object</code> | Message from driver, containing address of connected token |

<a name="handleVibrate"></a>

## handleVibrate(action)
Logs to event log when a token has been vibrated

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| action | <code>Object</code> | Message from driver, containing address of vibrated token, and duration of vibration. |

<a name="handleDisplayPattern"></a>

## handleDisplayPattern(action)
Logs to event log when a token has its display pattern changed and updates current token information if the token is selected in the interface.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| action | <code>Object</code> | Message from driver, containing address of changed token, and the display pattern. |

<a name="handleLedChange"></a>

## handleLedChange(action)
Logs to event log when a token has a change to its LED status, as well as updating the user interface

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| action | <code>Object</code> | Message from the driver, containing address of changed token, and new LED status. |

<a name="handleLedOff"></a>

## handleLedOff(action)
Logs to event log when a tokens led has been switched off, as well as updating the user interface.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| action | <code>Object</code> | Message from the driver, containing address of changed token and new LED status |

<a name="handleLedBlink"></a>

## handleLedBlink(action)
Logs to event logger when a tokens led is blinking.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| action | <code>Object</code> | Message from driver containing token address, duration and frequency of blinking. |

<a name="updateCurrentTokenInfo"></a>

## updateCurrentTokenInfo()
Retrieves currently selected token from the TokenManager. Updates current token information in the user interface, and prepares the token for interaction.

**Kind**: global function  
<a name="drawLedPattern"></a>

## drawLedPattern()
Draws led pattern of current token on canvas in user interface

**Kind**: global function  
<a name="setCurrentToken"></a>

## setCurrentToken(address)
Triggered when a token is selected in the user interface
Sets current token to selected token, so it can be executed user interactions on.
If the user interaction "move token to token" is active, the token that is selected to be moved next to a token will be moved next to this token.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| address | <code>number</code> | Address of selected token |

<a name="moveTokenToConstraint"></a>

## moveTokenToConstraint(address, constraint)
Triggers token-constraint event in driver. Can be given input from code, otherwise address and constraint will be retrieved from user interface.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| address | <code>number</code> | *{optional}* Address of token that should be moved. |
| constraint | <code>number</code> | *{optional}* Constraint that token should be moved to. |

<a name="toggleMoveTokenToToken"></a>

## toggleMoveTokenToToken()
Triggered from user interface. Deactivates and activates appropriate buttons.

**Kind**: global function  
<a name="moveTokenToToken"></a>

## moveTokenToToken(movingTokenAddress, toTokenAddress)
Triggers token-token event in driver, simulating moving one token next to another, and logs to event logger.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| movingTokenAddress | <code>number</code> | *{optional}* Address of token being moved. |
| toTokenAddress | <code>number</code> | *{optional}* Address of token being moved next to. |

<a name="tapToken"></a>

## tapToken(address)
Triggers token event in driver, simulating a token being tapped, and log to event logger.
If no input parameters are given, they will be retrieved from user interface.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| address | <code>number</code> | *{optional}* Address of token being tapped. |

<a name="doubleTapToken"></a>

## doubleTapToken(address)
Triggers token event in driver, simulating a token being double tapped, and logs to event logger.
If no input parameters are given, they will be retrieved from user interface.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| address | <code>number</code> | *{optional}* Address of token being double tapped |

<a name="shakeToken"></a>

## shakeToken(address)
Triggers token event in driver, simulating a token being shaken, and logs to event logger.
If no input parameters are given, they will be retrieved from user interface.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| address | <code>number</code> | *{optional} Address of token being shaken. |

<a name="tiltToken"></a>

## tiltToken(address)
Triggers token event in driver, simulating a token being tilted, and logs to event logger.
If no input parameters are given, they will be retrieved from user interface.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| address | <code>number</code> | *{optional} Address of token being tilted. |

<a name="rotateToken"></a>

## rotateToken(direction, address)
Triggers token event in driver, simulating a token being tilted, and logs to event logger.
If no input parameters are given, they will be retrieved from user interface.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| direction | <code>number</code> | Direction of rotation 1=clockwise, 0=counter clockwise. |
| address | <code>number</code> | *{optional} Address of token being tilted. |

<a name="loadConnectedTokens"></a>

## loadConnectedTokens()
Loads connected tokens from the game implementation and injects them with associated buttons into user interface.

**Kind**: global function  
