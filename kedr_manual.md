# KEDR 0.5 Reference Manual

_Authors: Eugene Shatokhin, Andrey Tsyvarev_

**KEDR Framework version 0.5 (May 12, 2014)**

Copyright © 2012-2014 KEDR development team

Copyright © 2010-2012 Institute for System Programming of the Russian Academy of Sciences (ISPRAS)

## Table of Contents

<dl>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_intro'>Introduction</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_overview'>Overview</a></dt>
<dd><dl><dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_overview#general'>General</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_overview#types-of-analysis-kedr-supports'>Types of Analysis KEDR Supports</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_overview#system-requirements'>System Requirements</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_overview#common-use-case'>Common Use Case</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_overview#key-technologies-kedr-relies-upon'>Key Technologies KEDR Relies Upon</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_overview#limitations'>Limitations</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_overview#reporting-bugs-and-asking-questions'>Reporting Bugs and Asking Questions</a></dt>
</dl>
</dd>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_getting_started'>Getting Started</a></dt>
<dd><dl><dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_getting_started#installation'>Installation</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_getting_started#analyzing-the-sample-module'>Analyzing the Sample Module</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_getting_started#detecting-memory-leaks'>Detecting Memory Leaks</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_getting_started#fault-simulation'>Fault Simulation</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_getting_started#call-monitoring-call-tracing'>Call Monitoring (Call Tracing)</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_getting_started#doing-it-all-at-once'>Doing It All at Once</a></dt>
</dl>
</dd>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_using_kedr'>Using KEDR</a></dt>
<dd><dl><dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_using_kedr#controlling-kedr'>Controlling KEDR</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_using_kedr#capturing-the-trace'>Capturing the Trace</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_using_kedr#how-kedr-works'>How KEDR Works</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_using_kedr#call-monitoring-call-tracing'>Call Monitoring (Call Tracing)</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_using_kedr#fault-simulation'>Fault Simulation</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_using_kedr#detecting-memory-leaks'>Detecting Memory Leaks</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_using_kedr#analyzing-the-call-location-information'>Analyzing the Call Location Information</a></dt>
</dl>
</dd>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_extend'>Customizing and Extending KEDR</a></dt>
<dd><dl><dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_extend#using-code-generator-to-create-custom-modules'>Using Code Generator to Create Custom Modules</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_extend#writing-custom-payloads-for-call-monitoring'>Writing Custom Payloads for Call Monitoring</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_extend#tracehappensbefore-parameter-for-call-monitoring'>trace.happensBefore Parameter for Call Monitoring</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_extend#writing-custom-payloads-for-fault-simulation'>Writing Custom Payloads for Fault Simulation</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_extend#writing-custom-scenarios-for-fault-simulation'>Writing Custom Scenarios for Fault Simulation</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_extend#implementing-custom-types-of-analysis'>Implementing Custom Types of Analysis</a></dt>
</dl>
</dd>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_reference'>KEDR Reference</a></dt>
<dd><dl><dt><a href='kedr_manual_reference#API_for_Payload_Modules'>API for Payload Modules</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_reference#creating-trampolines'>Creating Trampolines</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_reference#standard-payloads-for-call-monitoring'>Standard Payloads for Call Monitoring</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_reference#standard-fault-simulation-payloads'>Standard Fault Simulation Payloads</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_reference#standard-fault-simulation-scenarios'>Standard Fault Simulation Scenarios</a></dt>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_reference#api-for-fault-simulation'>API for Fault Simulation</a></dt>
</dl>
</dd>
<dt><a href='https://github.com/euspectre/kedr/wiki/kedr_manual_glossary'>Glossary</a></dt>

</dl>