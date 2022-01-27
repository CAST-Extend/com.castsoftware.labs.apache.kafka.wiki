Welcome to the com.castsoftware.labs.apache.kafka wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)

<a name="introduction"></a>
# Introduction 
This extension provides 2 blackbox file defining logging methods as target for **Avoid Log forging vulnerabilities** as well as input methods that will be used by all injection flaw searches performed by the Security Analyzer.     

<a name="situation"></a>
# In what situation should you install this extension?
When you JEE application uses either Apache Kafka Producer API or Consumer API to send messages or subscribe to messages.          

How can one notice such a configuration is required ?       
Looking at the Maven dependencies, or looking at Security Analyzer's log for methods having no implementation nor definition.        

List of supported libraries and classes (partial support) for the last release :    

| Library name             | namespace or class               | promoted in AIP since V. |
| -------------------------|:-------------------------------- |:------------------------ |
| Apache Kafka             | methods of class org.apache.kafka.clients.producer.KafkaProducer | not yet |
| Apache Kafka             | methods of class org.apache.kafka.clients.consumer.KafkaConsumer | not yet |

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.25** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 and CSS4 | Oracle | Microsoft |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the 2 custom blackbox files named **`kafka_input_2.1.0-alpha1`** and **`kafka_logging_2.1.0-alpha1`** (version will vary) have been loaded correctly as follow:              

2019-12-10 23:33:08,924 [1] INFO  Load blackbox files in active extension folders     
2019-12-10 23:33:08,925 [1] INFO  Adding blackbox  
 C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.labs.apache.kafka.2.1.0\configuration\blackboxes\JEE_Kafka_input.blackbox.xml     
2019-12-10 23:33:08,926 [1] INFO  Validating kafka_input_2.1.0-alpha1     
2019-12-10 23:33:08,930 [1] INFO  Adding blackbox  
 C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.labs.apache.kafka.2.1.0\configuration\blackboxes\JEE_Kafka_logging.blackbox.xml     
2019-12-10 23:33:08,931 [1] INFO  Validating kafka_logging_2.1.0-alpha1    

 
...    TO BE UPDATED     


2) Check that the search **Process flaw 16 of 20: Log Forging** has couple of entrypoints (the number of calls to logging target methods (send). This is the number of flaw searches.     
**`Tested= 0 entrypoints, Found= 0 flaws`**     would be the sign that either the application does not use Apache Kafka Producer API directly, or that the blackbox did not apply correctly.


<a name="expect"></a>
# What results can you expect?

Flaw search for QR "Avoid Log forging vulnerabilities" will be enabled for JEE applications using Apache Kafka Producer API.         
All Flaw searches will be enabled for JEE applications using Apache Kafka Consumer API (data acquisition considered as tainted input).        

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements
 
- Add support for Spring for Apache Kafka (KafkaTemplate, ...)     
- Add support for Spring for Apache Kafka message-driven POJOs with @KafkaListener annotations and interface MessageListener's onMessage()  
- Add support for com.ibm.streamsx.topology.messaging.kafka.KafkaConsumer   
- Add support for Kafka .NET Client : Confluent.Kafka library, for method consumer.Consume   


## Release Notes

## Version 2.1.0 Release Notes
* Initial publication, after several private tests
*  Defines 4 target methods for Log Forging (Producer API) and 4 input methods (Consumer API)    

## Version 2.2.0 Release Notes
* Move to Network.readAPI, in order to align with other queuing middleware (JMS, IBM MQ, MSMQ, ...). This will require AIP 8.3.25 or above.   



