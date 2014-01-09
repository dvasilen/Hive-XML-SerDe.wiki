## Installation 
Download the latest version of the [hivexmlserde.jar](http://search.maven.org/#search|ga|1|a%3A%22hivexmlserde%22) and copy it to HIVE_HOME/auxlib

## Usage 

The XML SerDe allows the user to map the XML schema to Hive data types through the Hive Data Definition Language (DDL), according to the following rules.

CREATE [EXTERNAL] TABLE &lt;table_name&gt; (&lt;column_specifications&gt;)    
ROW FORMAT SERDE "com.ibm.spss.hive.serde2.xml.XmlSerDe"    
WITH SERDEPROPERTIES (  
["xml.processor.class"="&lt;xml_processor_class_name&gt;",]  
"column.xpath.&lt;column_name&gt;"="&lt;xpath_query&gt;",  
... 
["xml.map.specification.&lt;element_name&gt;"="&lt;map_specification&gt;"  
...   
]  
)  
STORED AS  
INPUTFORMAT "com.ibm.spss.hive.serde2.xml.XmlInputFormat"   
OUTPUTFORMAT "org.apache.hadoop.hive.ql.io.IgnoreKeyTextOutputFormat"   
[LOCATION "&lt;data_location&gt;"]   
TBLPROPERTIES (   
"xmlinput.start"="&lt;start_tag ",   
"xmlinput.end"="&lt;end_tag&gt;"   
);  

For example, the following XML...   

&lt;records&gt;   
 &lt;record customer_id=&quot;0000-JTALA&quot;&gt;    
  &lt;demographics&gt;   
   &lt;gender&gt;F&lt;/gender&gt;   
   &lt;agecat&gt;1&lt;/agecat&gt;   
   &lt;edcat&gt;1&lt;/edcat&gt;   
   &lt;jobcat&gt;2&lt;/jobcat&gt;   
   &lt;empcat&gt;2&lt;/empcat&gt;    
   &lt;retire&gt;0&lt;/retire&gt;  
   &lt;jobsat&gt;1&lt;/jobsat&gt;      
   &lt;marital&gt;1&lt;/marital&gt;       
   &lt;spousedcat&gt;1&lt;/spousedcat&gt;       
   &lt;residecat&gt;4&lt;/residecat&gt;    
   &lt;homeown&gt;0&lt;/homeown&gt;   
   &lt;hometype&gt;2&lt;/hometype&gt;   
   &lt;addresscat&gt;2&lt;/addresscat&gt;  
 &lt;/demographics&gt;   
 &lt;financial&gt;   
   &lt;income&gt;18&lt;/income&gt;   
   &lt;creddebt&gt;1.003392&lt;/creddebt&gt;  
   &lt;othdebt&gt;2.740608&lt;/othdebt&gt;  
   &lt;default&gt;0&lt;/default&gt;   
  &lt;/financial&gt;   
 &lt;/record&gt;   
&lt;/records&gt;    
...would be represented by the following Hive DDL.  

CREATE TABLE xml_bank(customer_id STRING, demographics map&lt;string,string&gt;, financial map&lt;string,string&gt;)  
ROW FORMAT SERDE ’com.ibm.spss.hive.serde2.xml.XmlSerDe’  
WITH SERDEPROPERTIES (   
"column.xpath.customer_id"="/record/@customer_id",   
"column.xpath.demographics"="/record/demographics/*",  
"column.xpath.financial"="/record/financial/*"   
)   
STORED AS   
INPUTFORMAT ’com.ibm.spss.hive.serde2.xml.XmlInputFormat’   
OUTPUTFORMAT ’org.apache.hadoop.hive.ql.io.IgnoreKeyTextOutputFormat’   
TBLPROPERTIES (   
"xmlinput.start"="&lt;record customer",   
"xmlinput.end"="&lt;/record&gt;"  
); 
  
## Limitations

Only the XPath 1.0 specification is currently supported. The local part of the qualified names for the elements and attributes are used when handling Hive field names. The namespace prefixes are ignored.

## XML to Hive Data Types Mapping

The data modeled in XML can be transformed to the Hive data types using the conventions documented
below.

### Structures

The XML element can be directly mapped to the Hive structure type so that all the attributes become the
data members. The content of the element becomes an additional member of primitive or complex type.

#### XML data
&lt;result name="ID_DATUM"&gt;03.06.2009&lt;/result&gt;   
#### Hive DDL and raw data  
struct&lt;name:string,result:string&gt;    
{"name":"ID_DATUM", "result":"0.3.06.2009"}

### Arrays
The XML sequences of elements can be represented as Hive arrays of primitive or complex type. The
following example shows how the user can define an array of strings using content of the XML &lt;result&gt;
element.
#### XML data
&lt;result&gt;03.06.2009&lt;/result&gt;       
&lt;result&gt;03.06.2010&lt;/result&gt;      
&lt;result&gt;03.06.2011&lt;/result&gt;    
#### Hive DDL and raw data
result array&lt;string&gt;    
{"result":["03.06.2009","03.06.2010",...]}

### Maps
The XML schema does not provide native support for maps. There are three common approaches to
modeling maps in XML. To accommodate the different approaches we use the following syntax:
"xml.map.specification.&lt;element_name&gt;"="&lt;key&gt;-&gt;&lt;value&gt;"
where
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

## Note
It is important to note that due to Apache Hive issue with propagating table properties to the Hadoop InputFormat you have to set the xmlinput.start and xmlinput.end values explicitly for your Hive session as shown below:

set xmlinput.start=&lt;record customer;   
set xmlinput.end=&lt;/record&gt;;  


