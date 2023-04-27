The CQL authoring language standard provides measure developers with tools to create human readable logic with the precision needed for the clinical quality domain. As an example, a measure developer has written CQL logic defining the “Initial Population” for the eCQM Measure123.

![image](https://user-images.githubusercontent.com/8173551/234939289-4d40cb6c-e23a-434f-9f58-ff777145d00b.jpeg)

# Parsing Data Types and Elements from ELM/CQL

This specific measure is looking for all female patients from the ages of 24-64 with a “Qualifying Encounter”. The measure developer uses CQL to further specify that “Qualifying Encounters” are data entries with the data type of “Encounter” and codes from the “Office Visit” and “Telephone Visit” value sets. The measure developer also specifies that they are not looking for all encounters, just ones that finished during the “Measurement Period.”

Once a measure developer has completed writing the CQL for a specific measure, the human readable logic is converted into the ELM. ELM files (provided as XML and JSON) are specifically designed for machine processing and provide the necessary information to retrieve data from an EHR as well as perform measure calculation. Chapter 6 of the CQL specification discusses the relationships between CQL and ELM. 
For this landscape analysis, the MITRE team developed an ELM parser to extract the combination of data types, value sets, and elements used in a single eCQM or a group of eCQMs. The input to the ELM Parser is a nested directory of ELM files that have been translated from CQL to ELM using the CQL-to-ELM Translator.  The nesting structure of the directory separates the ELM files generated for specific eCQMs (e.g., Measure123 in the example above) from shared ELM files (e.g., StatusFHIR in the example above) generated for all eCQMs. The inputs to the ELM Parser can either be ELM files generated from the existing set of eCQMs using the QDM data model for 2023 IQR and QPP reporting, or they can be ELM files generated for the CMS eCQMs under conversion to the FHIR/QI-Core data model.

Once the ELM files are loaded into the parser, the parser traverses the eCQM’s logic to find all elements used by the measure. The parser then associates each element with every combination of data type and value set using that element in the logic. Below are two examples that illustrate parsing the elements from the sample eCQM Measure123. 

Example 1 of ELM parsing:

1.	The measure logic defines a concept named “Valid Encounters” that uses the “Period” element.

<img width="362" alt="image" src="https://user-images.githubusercontent.com/8173551/234939799-335a551c-1201-4f15-a743-163b41636f0c.png">

2.	“Valid Encounters” is a union of two data types.

<img width="362" alt="image" src="https://user-images.githubusercontent.com/8173551/234939855-9619c98a-0f45-423d-a8be-0813f38a1b53.png">

3.	An “Encounter” resource with a code from the “Office Visit” value set is an example of a “Valid Encounter”.
Note: The “Office Visit” code is represented with the “type” element.

<img width="362" alt="image" src="https://user-images.githubusercontent.com/8173551/234939909-e4f25d49-0e87-4d62-a81b-b4948e96b659.png">

Example 2 of ELM parsing:

1.	The measure logic defines a concept named “E” that uses the “status” element. 

<img width="282" alt="image" src="https://user-images.githubusercontent.com/8173551/234939965-e880d040-83ea-48d0-aa25-3e2805c004fa.png">
 
2.	 “E” is an alias for the “Enc” parameter being passed into the “Finished Encounter” function from the StatusFHIR library. 

<img width="286" alt="image" src="https://user-images.githubusercontent.com/8173551/234939998-9c422d37-e6d1-49ee-bdb1-ea12d108ae83.png">

3.	The “Qualifying Encounter” definition in Measure123 calls the “Finished Encounter” function. 

<img width="362" alt="image" src="https://user-images.githubusercontent.com/8173551/234940032-95d7b4df-0a72-4cb8-87d8-6cbe4a410bf8.png">

4.	An “Encounter” resource with a code from the “Office Visit” value set is being passed into the “Finished Encounter” function.
Note: The “Office Visit” code is represented with the “type” element.

<img width="362" alt="image" src="https://user-images.githubusercontent.com/8173551/234940057-b87dad6e-db95-44d8-882d-272b44b703f2.png">

The output of the ELM parser is a CSV file in the format shown in the figure below. If the data model used by the CQL was QDM, then it will output QDM data elements, otherwise it will output FHIR elements. The example below is for ELM files that were written against the FHIR data model. Note, for QI-Core measures, the FHIR Profile (e.g., http://hl7.org/fhir/us/qicore/StructureDefinition/qicore-encounter) for the data type specified in the CQL is extracted directly from the ELM.
 
<img width="362" alt="image" src="https://user-images.githubusercontent.com/8173551/234940193-72701501-b56c-4313-9006-2f3c3802658d.png">

The resulting CSV can be used to quantify the use of specific data classes and elements for a given set of measures. This information can then be used to better understand how specific IGs and Profiles are being used.

# Application of the QDM to QI-Core map

For the QDM-encoded eCQMs, after using the ELM parser to get the QDM data elements, we used the QDM to QI-Core mapping and analyzed the outputs. The figure below shows an example from a QDM-encoded eCQM. In this example, the eCQM is using the QDM DataType “Encounter, Performed” which is mapped to the “qicore-encounter”.  The logic in the eCQM also uses the encounter’s “relevantPeriod” to constrain the encounter to a specific measurement period.

<img width="360" alt="image" src="https://user-images.githubusercontent.com/8173551/234940773-b270d599-2bf9-46db-bd7b-1aab202b2233.png">

As a result of parsing this QDM-encoded eCQM and applying the QDM to QI-Core mapping, we can infer what profiles and elements are expected to be used in QI-Core encoded measures. In the example above, we would expect that a QI-Core version of this measure will require the “qicore-encounter” profile as well as the “status”, “type”, and “period” elements.
