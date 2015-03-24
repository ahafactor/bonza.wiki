## Introduction

This document offers a semi-formal specification of the Bonza framework. As the project evolves, the specification may change. In the future, the document can be used as the basis for a Quick Reference or User Guide.

Bonza Framework is designed to simplify writing and maintaining web applications by using a declarative, XML-based, language for defining _applets_ - objects that have visual representation and behavior. 

An applet is attached to elements in the web page using their `class` attribute. Each element has its own _state_ - a value of an arbitrary data type (e.g. an object) that determines the element's content and affects its behavior. The applet describes how the state changes in reaction to external events. 

In addition, an applet can receive messages (input) from other applets or itself and react on them. The reaction to a message can be:

* change of the internal state
* an action (or actions), such as:  
* producing output of a specific type
* requesting an asynchronous I/O operation
* producing a script to be run by the framework

## The Bonza language

The design of the Bonza language is based on the following principles:
* declarative paradigm
* static typing
* loose coupling

### Data Types

* `<none/>`  
The data type having no values.  

* `<integer/>`  
Represents an integer value.  

* `<number/>`  
Represents a floating-point value.  

* `<string/>`  
Represents a text string. 
 
* `<time/>`  
Represents a date/time value (i.e. a point in time). 
 
* `<interval/>`  
Represents a time interval value. 
 
* `<array>` _data-type_ `</array>`  
Represents a collection of items of given data type. For example, `<array> <string/> </array>` is collection of strings.  

* `<dictionary>` _data-type_ `</dictionary>`  
Represents an associative array (dictionary) of items of given data type.   

* _object-type_  
Objects are described separately.  

* `<func>` _argument-type_ _result-type_ `</func>`  

* `<action/>`  

* `<dynamic/>`  
Represents a dynamic value, such as one obtained from an external source. Bonza has no means of processing such values, but can convert them into appropriate statically typed values.  

* `<type name="`_name_`" />`  
A user-defined data type with given name (alias). 
 
* `<like>` _expression_ `</like>`  
The data type of the expression. Note that the expression does not need to be evaluated, since its type is always known statically.

### Objects

* `<prop name="`_name_`">` _data-type_ `</prop>` or `<prop name="`_name_`" />`  
A property with given name. If the data type is specified, a value of that type is attached to the property.  
* `<all>` _members_ `</all>`  

* `<any>` _variants_ `</any>`

### Expressions

* _formula_  
A formula calculating some value. See the next section for explanation and examples. 
 
* `<text>` _template_ `</text>`  
Formats a string according to the template. The template may contain fragments in the form `[%`_formula_`%]`; such a fragment will be substituted with the value of the formula, converted to a string if necessary. For example: `<text><strong>Hello, [%name%]!</strong></text>` will return "<strong>Hello, World!</strong>" if the context contains a variable `name` with the value "World". Note that if the text contains XML/HTML tags, it must satisfy the XHTML specification, otherwise the entire Bonza program (an XML file) will not compile.   
  
* `<calc>` _expression_ { `<where>` _statement_ `</where>` } `</calc>`  
A conditional expression. The `<where>` clauses are evaluated before calculating the expression, and any variables they define will be substituted into the expression. Each `<where>` clause can use the variables defined by the following `<where>` clauses. If any of the clauses fails, the whole expression fails. 
 
* `<wrap>` _statement_ `</wrap>`

* `<cast>` _expression_ `<to>` _data-type_ `</to>` `</cast>`

* `<list>` _expression_ { _expression_ } `</list>` 

* `<array>` `<size>` _expression_ `</size>` `<item index="`_name_`">` _expression_ `</item>` `</array>`  

* `<join>` _expression_ { _expression_ } `</join>`  

* `<find>` `<in>` _expression_ `</in>` `<item name="`_name_`">` _statement_ `</item>` `</find>`  
Returns the first item in the array given by the expression that makes the statement succeed when substituted for the variable with given name, or fails if such item is not found. For example:  
`<find> <in> A </in> <item name="x"> <is>x 'lt' 0</is> </item> </find>`  
finds the first negative item in array A or fails if all the items are non-negative.

* `<select>` `<in>` _expression_ `</in>` `<item name="`_name_`">` _statement_ `</item>` `</select>`  
Similar to `<find>`, but returns an array (possibly, empty) consisting of all the items that make the statement succeed.

* `<count>` `<in>` _expression_ `</in>` `<item name="`_name_`">` _statement_ `</item>` `</count>`  
Similar to `<select>`, but returns the number of items that make the statement succeed.

* `<sort>` `<in>` _expression_ `</in>` `<order by="`_name_,_name_`">` _expression_ `</order>` `</sort>`  
Sorts items in the array given by the first expression and returns the sorted array. The second expression determines how items are sorted and must return a numeric value, similarly to JavaScript's `sort` method for arrays. For example,  
`<sort> <in> A </in> <order by="x,y"> x - y </order> </sort>`  
will sort items in a numeric array A by their values.

* `<entries>` _entry_ { _entry_ } `</entries>`  
where each _entry_ is:  
`<entry>` _expression_ `<value>` _expression_ `</value>` `</entry>`   
Returns a dictionary consisting of given entries. For each entry, the string expression after `<entry>` is the key and the second expression is the associated value. All the values must be of the same data type. For example:  
`<entries>`  
`<entry> "ab" <value> "the muscles of the abdomen" </value> </entry>`  
`<entry> "aba" <value> "a fabric woven from goat hair and camel hair" </value> </entry>`  
`<entry> "abab" <value> "a Turkish sailor who plies in coasting craft" </value> </entry>`  
.  .  .  
`</entries>`

* `<dictionary>` `<size>` _expression_ `</size>` `<entry index="`_name_`">` _expression_ `<value>` _expression_ `</value>` `</entry>` `</dictionary>`  
Creates a new dictionary of given size and fills it with entries.

* `<merge>` _expression_ { _expression_ } `</merge>`  
Merges given dictionaries (must be of the same type) into one dictionary.

* `<keys>` _expression_ `</keys>`  
Returns all the different keys in a dictionary as an array.

* `<eval>` _expression_ `</eval>`  
Evaluates a Bonza expression represented as a string and returns a `<dynamic/>` value. For example,  
`<cast>`  
`<eval>`  
`<text><calc> a + b <where> <all> <def var="a">11</def> <def var="b">22</def> </all> </where> </calc></text>`  
`</eval>`  
`<to> <integer/> </to>`  
`</cast>`  
will return 33.

### Formulas

* _number_, integer or floating-point  
* "_text_"  
* _name_
* _formula_`(`_formula_`)`  
* _formula_`[`_formula_`]`  
* _formula_`#`  
* _formula_`@`_formula_  
* _formula_`.`_name_  
* _formula_ _operator_ _formula_  
* _formula_ _relation_ _formula_
* `{` _name_`:` _formula_ { `,` _name_`:` _formula_ } `}`  

### Statements

* `<def var="`_name_`">` _expression_ `</def>`
* `<unwrap>` _expression_ `</unwrap>`
* `<is>` _expression_ `</is>`
* `<all>` _statements_ `</all>`
* `<any>` _statements_ `</any>`
* `<not>` _statement_ `</not>`

### Actions

An action in Bonza is a value that requests an asynchronous change in the environment or just some dynamic information from it.

Note that an action is only a value that needs to be passed to the framework to be actually performed; computing an action has no side effects.

* `<redraw/>`  
forces the page element attached to the current instance to be redrawn

* `<output>` _expression_ `</output>`  
broadcasts the value of _expression_ to all the listeners of this applet

* `<input>` _expression_ `</input>`  
simulates input of the value of _expression_ for the current instance of the applet

* `<get>` `<url>` _expression_ `</url>` `<success result="`_name_`">` _expression_ `</success>` `<error msg="`_name_`">` _expression_ `</error>` `</get>`  

* `<run>` `<script>` _expression_ `</script>` `<success result="`_name_`">` _expression_ `</success>` `<error msg="`_name_`">` _expression_ `</error>` `</run>`  

* `<delay>` `<input>` _expression_ `</input>` `<by>` _expression_ `</by>` `</delay>`  

* `<now time="`_name_`">` _expression_ `</now>`  

* `<random number="`_name_`">` _expression_ `</random>` 

* `<save>` `<key>` _expression_ `</key>` `<value>` _expression_ `</value>` `</save>`  

* `<restore>` `<key>` _expression_ `</key>` `<value name="`_name_`">` _expression_ `</value>` `</restore>`  




### Applets

An applet is defined using an XML element with the following structure:

`<applet name="`_name_`" idfunc="`_name_`">`  
`<state name="`_name_`">` _data-type_ `</state>`  
`<content>` _expression_ `</content>`  
`<init arg="`_name_`">` `<state>` _expression_ `</state>` `<actions>` { _expression_ } `</actions>` `</init>`  
`<respond>` `<input name="`_name_`">` _data-type_ `</input>` `<state>` _expression_ `</state>` `<actions>` { _expression_ } `</actions>` `</respond>`  
`<accept sender="`_name_`" data="`_name_`">` { _listener_ } `</accept>`   
`<events data="`_name_`">` { _event-handler_ } `</events>`  
`</applet>`  

Let's consider each element of the definition separately.

* `<applet name="`_name_`" idfunc="`_name_`">`  
Each applet is associated with an individual name. It is used to address a particular applet within the applet library (for example, in the `accept` section of another applet).

The `idfunc` attribute specifies the name for a helper function with a string argument that returns a unique id for a child element of the element associated with an instance of this applet. This function can be used, for example, in the `content` section to assign the `id` attribute to the elements created by this applet. If this attribute is omitted, the default value is `id`.

* `<output>` _data-type_ `</output>`  

* `<state name="`_name_`">` _data-type_ `</state>`  
Every instance of the applet has its own state. Its type is determined by the `<state>` element of the applet's definition. The value of the `name` attribute is used in the following elements to refer to the current state of the instance. For example:
`<state name="state">`
`<like> { description: "", count: 0 } </like>`
`</state>`

* `<content>` _expression_ `</content>`  
This expression determines the HTML content of the page element associated with a particular instance of the applet. For example:  
`<content>`  
`<text>`  
`<strong> Description: </strong>&nbsp;[%state.description%]<br/>`  
`<strong> Count: </strong>&nbsp;[%state.count%]`  
`<button id="[%id('edit')%]" class="[%class('action')%]">Edit</button>`   
`</text>`  
`</content>`

* `<init arg="`_name_`">` `<state>` _expression_ `</state>` `<actions>` { _expression_ } `</actions>` `</init>`  
This element determines the initial state of an instance and the actions performed after the initialization. 

When defining a page element attached to an instance of the applet, it is possible to pass additional string data (using the custom attribute _data-arg_). The value of the `arg` attribute of the `init` section is the variable used to refer to the value of the _data-arg_ attribute. If the _data-arg_ attribute wasn't supplied, the value of this variable is an empty string.

* `<respond>` `<input name="`_name_`">` _data-type_ `</input>` `<state>` _expression_ `</state>` `<actions>` { _expression_ } `</actions>` `</respond>`  

* `<events data="`_name_`">` { _event-handler_ } `</events>`  
An applet can also react to external events, such as clicking inside the corresponding page element. Event handlers are described in a separate section.

* `<accept sender="`_name_`" data="`_name_`">` { _listener_ } `</accept>`  
Listeners are described separately.

It's easy to see that an applet follows the common MVC architectural pattern, where the `<state>` element represents Model, `<content>` - View, and `<init>`, `<respond>` and `<events>` constitute Controller. The `<output>` and `<accept>` elements implement the Observer design pattern.

### Listeners

Listeners are needed to receive output data from other applets. 

A listener has the following definition:

`<from applet="`_name_`" data="`_name_`">` _expression_ `</from>`

The `applet` attribute is the name of the applet to receive data from. The `data` attribute is the variable that refers to the data received in the following expression. _expression_ is an expression of the input type of the current applet that converts the output data received from the other applet.

### Events

Each event handler in the `events` section reacts to a certain event by computing a value that is passed to the `respond` section to compute the new state and actions. This value must be obviously of the input type specified in the `respond` section.

The data type of the value of the variable specified in the `<events data="`_name_`">` section header (called thereafter _data parameter_) depends on the actual event type.

An event handler is one of the following:

* `<click>` _expression_ `</click>`  
Invoked when the user clicks inside the page element associated with an instance of the current applet. The data parameter is `<none/>`.

* `<mouseover>` _expression_ `</mouseover>`
* `<mouseout>` _expression_ `</mouseout>`
* `<mousedown>` _expression_ `</mousedown>`
* `<mouseup>` _expression_ `</mouseup>`
* `<keypress>` _expression_ `</keypress>`
* `<keydown>` _expression_ `</keydown>`
* `<keyup>` _expression_ `</keyup>`  
* `<submit>` _expression_ `</submit>`  
* `<focus>` _expression_ `</focus>`  
* `<blur>` _expression_ `</blur>`  
* `<change>` _expression_ `</change>`  


### Libraries

A library is a self-contained collection of applets. It may also include auxiliary type and data definitions and specifications of applets imported from other libraries.

A library definition has the following structure:

`<library classfunc="`_name_`" trace="``none` | `all` | { `actions` | `expr` | `stmt` } `">` { _definition_ } `</library>`

where _definition_ can be:

* `<typedef name="`_name_`">` _data-type_ `</type>`  
to define an alias to a complex data type

* `<import library="`_URL_`">` { _data-spec_ } { _applet-spec_ } `</import>`  
to reuse applets from an external library

* `<common>` _statement_ `</common>`  
to define variables (e.g. functions) used throughout the library, or

* an applet definition, as above

Each _data-spec_ is the specification of a global variable from the external library that is imported into the current library:  

`<var name="`_new-name_`(`_old-name_`)">` _data-type_ `</var>`  
where _new-name_ is the variable name to use in the current library, _old-name_ is the name used in the imported library and _data-type_ is the data type of the variable (it must match the type specified in the `<common>` section of the imported library). 

Each _applet-spec_ is an external applet's specification:

`<applet name="`_new-name_`(`_old-name_`)">` _data-type_  `</applet>`  
where _new-name_ is the applet name to use in the current library, _old-name_ is the name used in the imported library and _data-type_ is the output data type of the applet (it must match the type specified in the `<output>` element of that applet). It can be omitted if the data type is `<none/>` or the `<output>` section is omitted in the external applet's definition.


### The Core

Every Bonza expression can refer to a global object called `core`, containing various useful functions and constants, grouped into several smaller objects: `core.math`, `core.time`, `core.string`, `core.format`, etc.

## Applet Instantiation and Use

To load and use an applet library in a web page, one needs to invoke the function `loadBonzaLibrary("`_URL_`")`, where _URL_ is the location of an XML file containing the library definition. Once that is done, every page element having the value of the `class` attribute like `"bonza-`_applet-class_`"` is automatically attached to the corresponding applet and an instance is created (with its own state). Since the content of the web page is constantly changing, the association between a particular element and an instance is established by using the `id` attribute; when a new element (i.e. new id) with the applet class is found, a new instance is automatically created and initialized, and when that id is no longer used, the corresponding applet instance is automatically destroyed.