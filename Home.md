The XML SerDe allows the user to map the XML schema to Hive data types through the Hive Data Definition Language (DDL), according to the following rules.

CREATE [EXTERNAL] TABLE <table_name> (&lt;column_specifications&gt;)    
ROW FORMAT SERDE "com.ibm.spss.hive.serde2.xml.XmlSerDe"    
WITH SERDEPROPERTIES (  
["xml.processor.class"="&lt;xml_processor_class_name&gt;",]  
"column.xpath.&lt;column_name&gt;"="&lt;xpath_query&gt;",  
... 
["xml.map.specification.&lt;element_name>"="&lt;map_specification&gt;"  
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

CREATE TABLE xml_bank(customer_id STRING, demographics map<string,string>, financial map<string,string>)  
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
