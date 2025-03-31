Welcome to the logops wiki!

# SYSLOG
The syslog protocol serves as a foundational standard for message logging across diverse computing systems, enabling the separation of message generation, storage, and analysis . Initially functioning as a de facto standard, its formal specifications were later documented by the Internet Engineering Task Force (IETF) in RFC 3164 in 2001, which was subsequently obsoleted by RFC 5424 in 2009 . This report aims to explore the structure of the syslog protocol as defined in these RFCs and to detail the various formats employed by Cisco devices throughout their history, alongside an examination of how platforms like Splunk, syslog-ng, and SolarWinds handle these messages. Understanding the nuances of syslog implementations, particularly those of major network vendors like Cisco, is crucial for effective network monitoring, security analysis, and log management. 

# Standard Syslog Protocol (RFC) Message Fields
The syslog protocol has evolved through different RFC specifications, primarily RFC 3164 and RFC 5424, each defining a specific message format.

## RFC 3164 (BSD Syslog Protocol)
RFC 3164, also known as the BSD Syslog Protocol, defines a plaintext format comprising three main parts: the PRI, the HEADER, and the MSG .   

* PRI Part: This section, enclosed in angle brackets (< >), contains the Priority value. The Priority is a numerical representation of both the Facility (source of the message) and the Severity (importance of the message). The Facility indicates the type of system or application that generated the log, such as kernel messages, user-level messages, or mail systems . Severity levels range from 0 (Emergency) to 7 (Debug), with lower numbers indicating higher severity . The Priority value is calculated as (Facility * 8) + Severity .   
* HEADER Part: This part contains a timestamp and the hostname or IP address of the message originator. The timestamp format is "Mmm dd hh:mm:ss" (e.g., "Oct 22 12:34:56"), representing the local time . The hostname field contains the hostname of the device as it knows itself or its IP address if a hostname is not available .   
* MSG Part: This section contains the actual log message and is further divided into the TAG and CONTENT. The TAG identifies the program or process that generated the message and is typically followed by a colon or a left square bracket indicating the start of the CONTENT . The CONTENT is the detailed description of the event .   


## RFC 5424 (Structured Syslog Protocol)
RFC 5424 introduced a more structured and extensible format to address some limitations of RFC 3164 . A typical RFC 5424 syslog message includes the following fields:   

* PRI: Similar to RFC 3164, this field indicates the message priority .   
* VERSION: This field specifies the version of the Syslog protocol being used, which is always "1" for RFC 5424 .   
* TIMESTAMP: RFC 5424 mandates a timestamp in the ISO 8601 format, including the year and timezone offset (e.g., "2025-01-03T14:07:15.003Z") . This format offers higher precision compared to RFC 3164.   
* HOSTNAME: This field contains the fully qualified domain name (FQDN) of the originating machine, if available. Otherwise, it may contain a static IP address, hostname, or the NILVALUE "-" .   
* APP-NAME: This field should identify the application or process that originated the message. The NILVALUE "-" can be used if no application name is available .   
* PROCID: This field is an identifier related to the process that generated the message. It is implementation-dependent, and the NILVALUE "-" can be used if no value is provided .   
* MSGID: This field should identify the type of message. Messages with the same MSGID should reflect events of the same semantics. The NILVALUE "-" should be used if no value is provided .   
* STRUCTURED-DATA: This part provides a mechanism to include structured information in the form of key-value pairs. It can contain zero or more structured data elements. If no structured data is present, this field MUST contain the NILVALUE "-" .   
* MSG: This part contains the free-form message providing details about the event. It should be encoded using UTF-8 .   


I examined the details within the syslog RFCs to grasp the technical specifications and the reasons behind the standard's evolution since its beginnings in the 1980s and its formal documentation in RFC 3164. The standard significantly advanced with RFC 5424, which brought in improvements like ISO-8601 timestamps and structured data.


***

# Cisco and Platform Specifics
Following the analysis of the RFCs, I shifted my attention to researching Cisco's documentation on their syslog formats, covering both historical and contemporary devices. 

My past experiences and newest research indicates that Cisco systems generally use the older RFC 3164 format, but they also have their own variations, including an 'EMBLEM' format with additional information like a mnemonic and message number. It seems newer Cisco devices might be adopting the more recent RFC 5424 standard, at least for timestamps.

When we configure a syslog server to receive, store, and display Cisco logs we must employ specific parsing techniques / configurations to correctly interpret the different fields and any Cisco-specific additions.

## Cisco Syslog formats.  
Cisco devices have employed various syslog message formats since their inception, generally aligning with or extending the standard RFC specifications. They also offer options to include sequence numbers or modify the timestamp format.

Older Cisco devices running IOS typically generate syslog messages that resemble the RFC 3164 format but with some Cisco-specific additions within the MSG part. A common format observed is:   

****<priority>: %facility-severity-mnemonic: description  

* Timestamp: Cisco IOS includes a timestamp, which can be in the format "Mmm dd hh:mm:ss" or can include milliseconds depending on the configuration .   
* Facility (within MSG): The %facility part within the message body is a Cisco-specific field indicating the source of the message, such as %LINEPROTO, %SYS, or %LINK . This is distinct from the facility encoded in the PRI part.   
* Severity (within MSG): The -severity part indicates the severity level of the message, mirroring the severity levels defined in the RFCs (0-7) .   
* Mnemonic: The -mnemonic is a unique code that identifies the specific type of syslog message generated by the Cisco device (e.g., UPDOWN, CHANGED, CONFIG_I) .   
* Description: This is the textual description of the event   

## Cisco ASA Firewalls
Cisco ASA firewalls utilize a slightly different format:
****%ASA-severity_level-syslog_ID: log_message .   

* %ASA: Indicates the message originates from a Cisco ASA firewall .   
* Severity Level: A numerical value (1-7) representing the severity of the message .   
* Syslog ID: A unique six-digit number identifying the specific syslog message . Cisco provides extensive documentation detailing these IDs .   
* Log Message: The detailed description of the event .   
By default, ASA devices might not include the hostname or IP address in the syslog header, requiring specific configuration to enable this. Refer to our configuration receipes to enable this.   

## Cisco NX-OS Switches
Cisco NX-OS, used in Nexus switches, employs a format similar to IOS but may include UTC timestamps and lacks the standard hostname/IP address in some configurations . A general format is:   
****<priority>:<timestamp> UTC: %facility-severity-mnemonic: message .   

However, configuration options exist to include the hostname and modify the timestamp format . Notably, Cisco NX-OS currently does not fully conform to RFC 5424, particularly regarding the inclusion of NILVALUE for the STRUCTURED-DATA and MSGID fields when no data is available .   


***

# Handling by Log Management Platforms
Log management platforms like Splunk, syslog-ng, and SolarWinds are designed to ingest, parse, and analyze syslog messages from various sources, including Cisco devices.

## Splunk
Splunk can process Cisco syslog messages using different methods. One common approach involves installing the "Cisco Networks Add-on for Splunk Enterprise" from Splunkbase . This add-on provides pre-built configurations to parse and understand Cisco's specific syslog formats, mapping fields like facility, severity, and mnemonic to searchable Splunk fields .   

Alternatively, administrators can manually configure Splunk to parse Cisco logs by defining sourcetypes and using regular expressions or Splunk's Interactive Field Extractor (IFX) to delineate the relevant fields . Splunk Connect for Syslog (SC4S) is another solution that offloads parsing from Splunk indexers, including specific support for Cisco devices and their various log formats . SC4S uses filters and parsers to normalize syslog data, reducing the need for add-ons on indexers .   

## syslog-ng
syslog-ng offers robust capabilities for parsing Cisco's non-standard syslog formats. It includes a dedicated cisco-parser() that can correctly parse the date and extract facility, severity, and mnemonic from various Cisco log message variations . This parser normalizes the parsed log messages, making Cisco-specific fields available as name-value pairs (e.g., .cisco.facility, .cisco.severity, .cisco.mnemonic) . To utilize the cisco-parser(), message parsing might need to be disabled in the source configuration using the flags(no-parse) option . syslog-ng can also leverage templates to format the parsed data into structured formats like JSON for easier analysis .   

## SolarWinds
SolarWinds products, such as Log Analyzer and Security Event Manager (SEM), can receive and process syslog messages from Cisco devices . SEM utilizes Syslog-ng as its underlying syslog daemon for receiving data . To parse Cisco logs, SEM employs connectors, which act as interpreters to read and translate the raw log data into normalized alerts . Users can configure specific connectors for Cisco devices, such as Cisco ASA, to ensure proper parsing and analysis . SolarWinds Log Analyzer also allows for the creation of custom log-processing rules to identify specific log entries based on conditions and trigger actions

## Comparison with Standard RFC
Cisco's syslog formats, while largely based on RFC 3164, introduce variations and Cisco-specific fields, especially in the message body. The inclusion of facility and severity within the MSG part in IOS and NX-OS, along with the mnemonic, provides more granular information about the event source and type than the standard RFC 3164 format alone . Cisco's use of a specific syslog ID in ASA devices allows for precise identification and filtering of events .   
While RFC 5424 offers a more structured and precise approach with features like ISO 8601 timestamps and structured data, Cisco's adoption has been gradual. Older IOS versions primarily adhere to RFC 3164, while newer platforms like ASA and NX-OS show partial adoption. NX-OS, for instance, does not fully implement the NILVALUE requirements of RFC 5424 . However, modern Cisco devices often provide options to use RFC 5424 compliant timestamp formats .

# Variations and Cisco-Specific Fields Handling
The Cisco-specific fields, such as the facility and mnemonic within the message body of IOS and NX-OS logs, and the syslog ID in ASA logs, are handled differently by the log management platforms.

* Splunk: The Cisco Networks Add-on is designed to recognize and index these Cisco-specific fields, making them searchable. Manual configuration using regular expressions can also extract these fields into Splunk fields for analysis .   
* syslog-ng: The cisco-parser() is specifically built to identify and extract the facility and mnemonic from the message body, storing them as structured name-value pairs that can be used for filtering and analysis .   
* SolarWinds: SEM's Cisco connectors are pre-configured to understand the structure of Cisco syslog messages, including the facility, severity, and message ID, allowing for normalization and correlation of events . Custom rules in Log Analyzer can also be created to target specific mnemonics or message IDs for alerting or filtering .   

# RFC Compliance Timeline for Cisco Syslog
Cisco's adoption of newer syslog RFCs, particularly RFC 5424, has been gradual and varies across different product lines.

* Early Devices (IOS): Primarily based on the original BSD syslog protocol (RFC 3164) .   
* ASA Firewalls: While also initially based on RFC 3164, newer ASA versions offer options to include RFC 5424 compliant timestamps .   
* NX-OS Switches: Show partial adoption of RFC 5424, with support for ISO 8601 timestamps but not full compliance regarding structured data handling .   
* Modern Trends: There is a general movement towards supporting more structured formats and better timestamp precision, aligning with the enhancements introduced in RFC 5424 . However, the prevalence of RFC 3164 remains significant due to its widespread support and the inertia of existing systems .   

# Modern Cisco Devices and RFC 5424 Structured Data Usage
Modern Cisco devices, while enhancing their syslog capabilities, do not universally or fully utilize the structured data features of RFC 5424 . While some platforms offer RFC 5424 compliant timestamps, the structured data field is often not populated or requires specific configurations that might not be enabled by default . This means that valuable information that could be conveyed in a structured format is often embedded within the free-form MSG part, requiring more advanced parsing techniques by log management platforms . The lack of consistent structured data usage across Cisco's product lines can pose challenges for organizations aiming for standardized log analysis.