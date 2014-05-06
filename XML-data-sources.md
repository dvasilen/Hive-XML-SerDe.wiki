## Installation 
Download the latest version of the [hivexmlserde.jar](http://search.maven.org/remotecontent?filepath=com/ibm/spss/hive/serde2/xml/hivexmlserde/1.0.4.0/hivexmlserde-1.0.4.0.jar) 

and copy it to HIVE_HOME/auxlib or add to hive session with command 
```
hive --auxpath LIB_PATH/hivexmlserde-x.x.x.x.jar).
```
## Usage 

The XML SerDe allows the user to map the XML schema to Hive data types through the Hive Data Definition Language (DDL), according to the following rules.
```sql
CREATE [EXTERNAL] TABLE <table_name> (<column_specifications>)
ROW FORMAT SERDE 'com.ibm.spss.hive.serde2.xml.XmlSerDe'
WITH SERDEPROPERTIES (
["xml.processor.class"="<xml_processor_class_name>",]
"column.xpath.<column_name>"="<xpath_query>",
... ["xml.map.specification.<element_name>"="<map_specification>"
...
]
)
STORED AS
INPUTFORMAT 'com.ibm.spss.hive.serde2.xml.XmlInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.IgnoreKeyTextOutputFormat'
[LOCATION "<data_location>"]
TBLPROPERTIES (
"xmlinput.start"="<start_tag ",
"xmlinput.end"="<end_tag>"
);
```
For example, the following XML...   
```xml
<records>
<record customer_id="0000-JTALA">
<demographics>
<gender>F</gender>
<agecat>1</agecat>
<edcat>1</edcat>
<jobcat>2</jobcat>
<empcat>2</empcat>
<retire>0</retire>
<jobsat>1</jobsat>
<marital>1</marital>
<spousedcat>1</spousedcat>
<residecat>4</residecat>
<homeown>0</homeown>
<hometype>2</hometype>
<addresscat>2</addresscat>
</demographics>
<financial>
<income>18</income>
<creddebt>1.003392</creddebt>
<othdebt>2.740608</othdebt>
<default>0</default>
</financial>
</record>
</records>
```
...would be represented by the following Hive DDL.  
```sql
CREATE TABLE xml_bank(customer_id STRING, demographics map<string,string>, financial map<string,string>)
ROW FORMAT SERDE 'com.ibm.spss.hive.serde2.xml.XmlSerDe'
WITH SERDEPROPERTIES (
"column.xpath.customer_id"="/record/@customer_id",
"column.xpath.demographics"="/record/demographics",
"column.xpath.financial"="/record/financial"
)
STORED AS
INPUTFORMAT 'com.ibm.spss.hive.serde2.xml.XmlInputFormat'
OUTPUTFORMAT 'org.apache.hadoop.hive.ql.io.IgnoreKeyTextOutputFormat'
TBLPROPERTIES (
"xmlinput.start"="<record customer",
"xmlinput.end"="</record>"
);
```  
## Limitations
* The entire XML file should be a single line (i.e. no newlines in the XML).
* Only the XPath 1.0 specification is currently supported. The local part of the qualified names for the elements and attributes are used when handling Hive field names. The namespace prefixes are ignored.

## XML to Hive Data Types Mapping

The data modeled in XML can be transformed to the Hive data types using the conventions documented
below.

### Structures

The XML element can be directly mapped to the Hive structure type so that all the attributes become the
data members. The content of the element becomes an additional member of primitive or complex type.

#### XML data
```xml
<result name="ID_DATUM">03.06.2009</result>
```
#### Hive DDL and raw data
```json
struct<name:string,result:string>
{"name":"ID_DATUM", "result":"0.3.06.2009"}
```
### Arrays
The XML sequences of elements can be represented as Hive arrays of primitive or complex type. The
following example shows how the user can define an array of strings using content of the XML &lt;result&gt;
element.
#### XML data
```xml
<result>03.06.2009</result>
<result>03.06.2010</result>
<result>03.06.2011</result>
```
#### Hive DDL and raw data
```json
result array<string>    
{"result":["03.06.2009","03.06.2010",...]}
```
### Maps
The XML schema does not provide native support for maps. There are three common approaches to
modeling maps in XML. To accommodate the different approaches we use the following syntax:
```
"xml.map.specification.<element_name>"="<key>-><value>"
``` where
* element_name - The name of the XML element to be considered as a map entry
* key - The map entry key XML node
* value - The map entry value XML node
The map specification for the given XML element should be defined under the SERDEPROPERTIES
section in the Hive table creation DDL. The keys and values can be defined using the following syntax:
* @attribute - The @attribute specification allows the user to use the value of the attribute as a key or value of the map.
* element - The element name can be used as a key or value.
* #content - The content of the element can be used as a key or value. As the map keys can only be of
primitive type the complex content will be converted to string.

The approaches to representing maps in XML, and their corresponding Hive DDL and raw data, is as
follows.

#### Element name to content 
The name of the element is used as a key and the content as a value. This is one of the common techniques and is used by default when mapping XML to Hive map types. The obvious limitation with this approach is that the map key can be only of type string.
##### XML data  
&lt;entry1&gt;value1&lt;/entry1&gt;    
&lt;entry2&gt;value2&lt;/entry2&gt;    
&lt;entry3&gt;value3&lt;/entry3&gt;   
##### Mapping, Hive DDL, and raw data
In this case you do not need to specify a mapping because the name of the element is
used as a key and the content as a value by default.
result map&lt;string,string&gt;    
{"result":{"entry1": "value1", "entry2": "value2", "entry3": "value3"}}

#### Attribute to Element Content
Use an attribute value as a key and the element content as a value.
##### XML data   
&lt;entry name=”key1”&gt;value1&lt;/entry&gt;
&lt;entry name=”key2”&gt;value2&lt;/entry&gt;
&lt;entry name=”key3”&gt;value3&lt;/entry&gt;
##### Mapping, Hive DDL, and raw data
"xml.map.specification.entry"="@name-&gt;#content"    
result map&lt;string,string&gt;    
{"result":{"key1": "value1", "key2": "value2", "key3": "value3"}}  

#### Attribute to Attribute
##### XML data
&lt;entry name=”key1” value=”value1”/&gt;
&lt;entry name=”key2” value=”value2”/&gt;
&lt;entry name=”key3” value=”value3”/&gt;
##### Mapping, Hive DDL, and raw data
"xml.map.specification.entry"="@name-&gt;@value"   
result map&lt;string,string&gt;   
{"result":{"key1": "value1", "key2": "value2", "key3": "value3"}}   

### Complex Content
Complex content being used as a primitive type will be converted to a valid XML string by adding a root
element called &lt;string&gt;. Consider the following XML:  
&lt;dataset&gt;
&lt;value&gt;10&lt;/value&gt;
&lt;value&gt;20&lt;/value&gt;
&lt;value&gt;30&lt;/value&gt;
&lt;/dataset&gt;  

The XPath expression /dataset/* will result in a number of &lt;value&gt; XML nodes being returned. If the
target field is of primitive type the implementation will transform the result of the query to the valid
XML by adding the &lt;string&gt; root node.

&lt;string&gt;
&lt;value&gt;10&lt;/value&gt;
&lt;value&gt;20&lt;/value&gt;
&lt;value&gt;30&lt;/value&gt;
&lt;/string&gt;

Note: The implementation will not add a root element &lt;string&gt; If the result of the query is a single XML element.

#### Text Content
The whitespace-only text content of an XML element is ignored.
