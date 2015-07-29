# KEDR 0.5 Reference Manual

_Authors: Eugene Shatokhin, Andrey Tsyvarev_

**KEDR Framework version 0.5 (May 12, 2014)**

Copyright © 2012-2014 KEDR development team

Copyright © 2010-2012 Institute for System Programming of the Russian Academy of Sciences (ISPRAS)

## Table of Contents

<dl>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_intro'>Introduction</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_overview'>Overview</a></dt>
<dd><dl><dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_overview#General'>General</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_overview#Types_of_Analysis_KEDR_Supports'>Types of Analysis KEDR Supports</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_overview#System_Requirements'>System Requirements</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_overview#Common_Use_Case'>Common Use Case</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_overview#Key_Technologies_KEDR_Relies_Upon'>Key Technologies KEDR Relies Upon</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_overview#Limitations'>Limitations</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_overview#Reporting_Bugs_and_Asking_Questions'>Reporting Bugs and Asking Questions</a></dt>
</dl>
</dd>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_getting_started'>Getting Started</a></dt>
<dd><dl><dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_getting_started#Installation'>Installation</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_getting_started#Analyzing_the_Sample_Module'>Analyzing the Sample Module</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_getting_started#Detecting_Memory_Leaks'>Detecting Memory Leaks</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_getting_started#Fault_Simulation'>Fault Simulation</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_getting_started#Call_Monitoring_(Call_Tracing)'>Call Monitoring (Call Tracing)</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_getting_started#Doing_It_All_at_Once'>Doing It All at Once</a></dt>
</dl>
</dd>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_using_kedr'>Using KEDR</a></dt>
<dd><dl><dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_using_kedr#Controlling_KEDR'>Controlling KEDR</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_using_kedr#Capturing_the_Trace'>Capturing the Trace</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_using_kedr#How_KEDR_Works'>How KEDR Works</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_using_kedr#Call_Monitoring_(Call_Tracing)'>Call Monitoring (Call Tracing)</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_using_kedr#Fault_Simulation'>Fault Simulation</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_using_kedr#Detecting_Memory_Leaks'>Detecting Memory Leaks</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_using_kedr#Analyzing_the_Call_Location_Information'>Analyzing the Call Location Information</a></dt>
</dl>
</dd>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_extend'>Customizing and Extending KEDR</a></dt>
<dd><dl><dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_extend#Using_Code_Generator_to_Create_Custom_Modules'>Using Code Generator to Create Custom Modules</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_extend#Writing_Custom_Payloads_for_Call_Monitoring'>Writing Custom Payloads for Call Monitoring</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_extend#trace.happensBefore_Parameter_for_Call_Monitoring'>trace.happensBefore Parameter for Call Monitoring</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_extend#Writing_Custom_Payloads_for_Fault_Simulation'>Writing Custom Payloads for Fault Simulation</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_extend#Writing_Custom_Scenarios_for_Fault_Simulation'>Writing Custom Scenarios for Fault Simulation</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_extend#Implementing_Custom_Types_of_Analysis'>Implementing Custom Types of Analysis</a></dt>
</dl>
</dd>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_reference'>KEDR Reference</a></dt>
<dd><dl><dt><a href='kedr_manual_reference#API_for_Payload_Modules'>API for Payload Modules</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_reference#Creating_Trampolines'>Creating Trampolines</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_reference#Standard_Payloads_for_Call_Monitoring'>Standard Payloads for Call Monitoring</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_reference#Standard_Fault_Simulation_Payloads'>Standard Fault Simulation Payloads</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_reference#Standard_Fault_Simulation_Scenarios'>Standard Fault Simulation Scenarios</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_reference#API_for_Fault_Simulation'>API for Fault Simulation</a></dt>
</dl>
</dd>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_glossary'>Glossary</a></dt>

</dl>