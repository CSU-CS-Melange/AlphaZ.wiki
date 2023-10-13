This file contains the primary breakpoints that complement the code [Code generation example](https://github.com/CSU-CS-Melange/AlphaZ/wiki/Code-generation-example).
These are the primary points of interest with respect to how code generation works.

These breakpoints correspond to the state of the repository at commit `aefe8dcd18822c38591abb4ee301cb33f8fce806`.
You may need to checkout this particular commit before importing if things have diverged significantly:
```
$ git checkout 0ccfc67c61bde13dfc9b31cfe43366ce3a321108
```

## Create a breakpoints file

Create a text file, called `codegen_breakpoints.bkpt`, with the following content:
```
<?xml version="1.0" encoding="UTF-8"?>
<breakpoints>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/edu.csu.melange.alphaz.mde/src-gen/alphaz/mde/CodeGen.java" type="1"/>
<marker charStart="2636" lineNumber="54" type="org.eclipse.jdt.debug.javaLineBreakpointMarker">
<attrib name="charStart" value="2636"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.jdt.debug.ui.JAVA_ELEMENT_HANDLE_ID" value="=edu.csu.melange.alphaz.mde/src-gen&lt;alphaz.mde{CodeGen.java[CodeGen"/>
<attrib name="charEnd" value="2702"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:CodeGen [line: 54] - generateScheduledCode(Program, String, CodeGenOptions, String, Boolean)"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="org.eclipse.jdt.debug.core.typeName" value="alphaz.mde.CodeGen"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/C/CodeGeneratorTemplateForC.java" type="1"/>
<marker charStart="3005" lineNumber="66" type="org.eclipse.jdt.debug.javaLineBreakpointMarker">
<attrib name="charStart" value="3005"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.jdt.debug.ui.JAVA_ELEMENT_HANDLE_ID" value="=org.polymodel.polyhedralIR.codegen/src&lt;org.polymodel.polyhedralIR.polyIRCG.generator.C{CodeGeneratorTemplateForC.java[CodeGeneratorTemplateForC"/>
<attrib name="charEnd" value="3033"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:CodeGeneratorTemplateForC [line: 66] - generate(CodeGenOptions, String)"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="org.eclipse.jdt.debug.core.typeName" value="org.polymodel.polyhedralIR.polyIRCG.generator.C.CodeGeneratorTemplateForC"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/C/CodeGeneratorTemplateForC.java" type="1"/>
<marker charStart="3492" lineNumber="77" type="org.eclipse.jdt.debug.javaLineBreakpointMarker">
<attrib name="charStart" value="3492"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.jdt.debug.ui.JAVA_ELEMENT_HANDLE_ID" value="=org.polymodel.polyhedralIR.codegen/src&lt;org.polymodel.polyhedralIR.polyIRCG.generator.C{CodeGeneratorTemplateForC.java[CodeGeneratorTemplateForC"/>
<attrib name="charEnd" value="3543"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:CodeGeneratorTemplateForC [line: 77] - generate(CodeGenOptions, String)"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="org.eclipse.jdt.debug.core.typeName" value="org.polymodel.polyhedralIR.polyIRCG.generator.C.CodeGeneratorTemplateForC"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/impl/LoopImpl.java" type="1"/>
<marker charStart="8828" lineNumber="290" type="org.eclipse.jdt.debug.javaLineBreakpointMarker">
<attrib name="charStart" value="8828"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.jdt.debug.ui.JAVA_ELEMENT_HANDLE_ID" value="=org.polymodel.polyhedralIR.codegen/src&lt;org.polymodel.polyhedralIR.polyIRCG.impl{LoopImpl.java[LoopImpl"/>
<attrib name="charEnd" value="8941"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:LoopImpl [line: 290] - generateScop()"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="org.eclipse.jdt.debug.core.typeName" value="org.polymodel.polyhedralIR.polyIRCG.impl.LoopImpl"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/PolyIRCodeGen.java" type="1"/>
<marker charStart="2488" lineNumber="72" type="org.eclipse.jdt.debug.javaLineBreakpointMarker">
<attrib name="charStart" value="2488"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.jdt.debug.ui.JAVA_ELEMENT_HANDLE_ID" value="=org.polymodel.polyhedralIR.codegen/src&lt;org.polymodel.polyhedralIR.polyIRCG.generator{PolyIRCodeGen.java[PolyIRCodeGen"/>
<attrib name="charEnd" value="2571"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:PolyIRCodeGen [line: 72] - generate(AbstractCodeGenerator, CodeGenOptions, CompilationUnit, String)"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="org.eclipse.jdt.debug.core.typeName" value="org.polymodel.polyhedralIR.polyIRCG.generator.PolyIRCodeGen"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/PolymodelCodeGenFacility.java" type="1"/>
<marker charStart="3430" lineNumber="92" type="org.eclipse.jdt.debug.javaLineBreakpointMarker">
<attrib name="charStart" value="3430"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.jdt.debug.ui.JAVA_ELEMENT_HANDLE_ID" value="=org.polymodel.polyhedralIR.codegen/src&lt;org.polymodel.polyhedralIR.polyIRCG.generator{PolymodelCodeGenFacility.java[PolymodelCodeGenFacility"/>
<attrib name="charEnd" value="3508"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:PolymodelCodeGenFacility [line: 92] - generate(DimensionsManager, Domain, List&lt;CodeGenStatement&gt;, CloogOptionSpecifier)"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="org.eclipse.jdt.debug.core.typeName" value="org.polymodel.polyhedralIR.polyIRCG.generator.PolymodelCodeGenFacility"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/PolymodelCodeGenFacility.java" type="1"/>
<marker charStart="3649" lineNumber="98" type="org.eclipse.jdt.debug.javaLineBreakpointMarker">
<attrib name="charStart" value="3649"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.jdt.debug.ui.JAVA_ELEMENT_HANDLE_ID" value="=org.polymodel.polyhedralIR.codegen/src&lt;org.polymodel.polyhedralIR.polyIRCG.generator{PolymodelCodeGenFacility.java[PolymodelCodeGenFacility"/>
<attrib name="charEnd" value="3712"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:PolymodelCodeGenFacility [line: 98] - generate(DimensionsManager, Domain, List&lt;CodeGenStatement&gt;, CloogOptionSpecifier)"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="org.eclipse.jdt.debug.core.typeName" value="org.polymodel.polyhedralIR.polyIRCG.generator.PolymodelCodeGenFacility"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/C/ScheduledC.java" type="1"/>
<marker charStart="5071" lineNumber="119" type="org.eclipse.jdt.debug.javaLineBreakpointMarker">
<attrib name="charStart" value="5071"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.jdt.debug.ui.JAVA_ELEMENT_HANDLE_ID" value="=org.polymodel.polyhedralIR.codegen/src&lt;org.polymodel.polyhedralIR.polyIRCG.generator.C{ScheduledC.java[ScheduledC"/>
<attrib name="charEnd" value="5110"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:ScheduledC [line: 119] - systemCodeGenenration(AffineSystem, CodeGenOptions, String)"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="org.eclipse.jdt.debug.core.typeName" value="org.polymodel.polyhedralIR.polyIRCG.generator.C.ScheduledC"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/C/ScheduledC.java" type="1"/>
<marker charStart="19678" lineNumber="485" type="org.eclipse.jdt.debug.javaLineBreakpointMarker">
<attrib name="charStart" value="19678"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.jdt.debug.ui.JAVA_ELEMENT_HANDLE_ID" value="=org.polymodel.polyhedralIR.codegen/src&lt;org.polymodel.polyhedralIR.polyIRCG.generator.C{ScheduledC.java[ScheduledC"/>
<attrib name="charEnd" value="19719"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:ScheduledC [line: 485] - generationPreProcessing()"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="org.eclipse.jdt.debug.core.typeName" value="org.polymodel.polyhedralIR.polyIRCG.generator.C.ScheduledC"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/ScopGenerator.java" type="1"/>
<marker charStart="1767" lineNumber="48" type="org.eclipse.jdt.debug.javaLineBreakpointMarker">
<attrib name="charStart" value="1767"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.jdt.debug.ui.JAVA_ELEMENT_HANDLE_ID" value="=org.polymodel.polyhedralIR.codegen/src&lt;org.polymodel.polyhedralIR.polyIRCG.generator{ScopGenerator.java[ScopGenerator"/>
<attrib name="charEnd" value="1811"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:ScopGenerator [line: 48] - generateScop(ParameterDomain, List&lt;String&gt;, List&lt;Statement&gt;, CloogOptionSpecifier)"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="org.eclipse.jdt.debug.core.typeName" value="org.polymodel.polyhedralIR.polyIRCG.generator.ScopGenerator"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/ScopGenerator.java" type="1"/>
<marker charStart="2037" lineNumber="53" type="org.eclipse.jdt.debug.javaLineBreakpointMarker">
<attrib name="charStart" value="2037"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.jdt.debug.ui.JAVA_ELEMENT_HANDLE_ID" value="=org.polymodel.polyhedralIR.codegen/src&lt;org.polymodel.polyhedralIR.polyIRCG.generator{ScopGenerator.java[ScopGenerator"/>
<attrib name="charEnd" value="2146"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:ScopGenerator [line: 53] - generateScop(ParameterDomain, List&lt;String&gt;, List&lt;Statement&gt;, CloogOptionSpecifier)"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="org.eclipse.jdt.debug.core.typeName" value="org.polymodel.polyhedralIR.polyIRCG.generator.ScopGenerator"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/ScopGenerator.java" type="1"/>
<marker charStart="3672" lineNumber="93" type="org.eclipse.jdt.debug.javaLineBreakpointMarker">
<attrib name="charStart" value="3672"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.jdt.debug.ui.JAVA_ELEMENT_HANDLE_ID" value="=org.polymodel.polyhedralIR.codegen/src&lt;org.polymodel.polyhedralIR.polyIRCG.generator{ScopGenerator.java[ScopGenerator"/>
<attrib name="charEnd" value="3776"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:ScopGenerator [line: 93] - generateScop(ParameterDomain, List&lt;String&gt;, List&lt;Statement&gt;, CloogOptionSpecifier)"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="org.eclipse.jdt.debug.core.typeName" value="org.polymodel.polyhedralIR.polyIRCG.generator.ScopGenerator"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/Xtend2CodeGen.java" type="1"/>
<marker charStart="1047" lineNumber="42" type="org.eclipse.jdt.debug.javaLineBreakpointMarker">
<attrib name="charStart" value="1047"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.jdt.debug.ui.JAVA_ELEMENT_HANDLE_ID" value="=org.polymodel.polyhedralIR.codegen/templates&lt;org.polymodel.polyhedralIR.codegen.xtend2{Xtend2CodeGen.java[Xtend2CodeGen"/>
<attrib name="charEnd" value="1080"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:Xtend2CodeGen [line: 42] - generate(AbstractModule, CompilationUnit)"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="org.eclipse.jdt.debug.core.typeName" value="org.polymodel.polyhedralIR.codegen.xtend2.Xtend2CodeGen"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseBody.xtend" type="1"/>
<marker charStart="2446" lineNumber="86" type="org.eclipse.jdt.debug.javaStratumLineBreakpointMarker">
<attrib name="charStart" value="2446"/>
<attrib name="org.eclipse.jdt.debug.pattern" value="org.polymodel.polyhedralIR.codegen.xtend2.BaseBody*"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.xtext.xbase.source.uri" value="platform:/resource/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseBody.xtend"/>
<attrib name="org.eclipse.jdt.debug.stratum" value="Xtend"/>
<attrib name="charEnd" value="2472"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.sourceName" value="BaseBody.xtend"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:BaseBody.xtend [line: 86]"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseBody.xtend" type="1"/>
<marker charStart="3218" lineNumber="110" type="org.eclipse.jdt.debug.javaStratumLineBreakpointMarker">
<attrib name="charStart" value="3218"/>
<attrib name="org.eclipse.jdt.debug.pattern" value="org.polymodel.polyhedralIR.codegen.xtend2.BaseBody*"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.xtext.xbase.source.uri" value="platform:/resource/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseBody.xtend"/>
<attrib name="org.eclipse.jdt.debug.stratum" value="Xtend"/>
<attrib name="charEnd" value="3247"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.sourceName" value="BaseBody.xtend"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:BaseBody.xtend [line: 110]"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseCodeUnit.xtend" type="1"/>
<marker charStart="671" lineNumber="21" type="org.eclipse.jdt.debug.javaStratumLineBreakpointMarker">
<attrib name="charStart" value="671"/>
<attrib name="org.eclipse.jdt.debug.pattern" value="org.polymodel.polyhedralIR.codegen.xtend2.BaseCodeUnit*"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.xtext.xbase.source.uri" value="platform:/resource/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseCodeUnit.xtend"/>
<attrib name="org.eclipse.jdt.debug.stratum" value="Xtend"/>
<attrib name="charEnd" value="694"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.sourceName" value="BaseCodeUnit.xtend"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:BaseCodeUnit.xtend [line: 21]"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseCodeUnit.xtend" type="1"/>
<marker charStart="1198" lineNumber="48" type="org.eclipse.jdt.debug.javaStratumLineBreakpointMarker">
<attrib name="charStart" value="1198"/>
<attrib name="org.eclipse.jdt.debug.pattern" value="org.polymodel.polyhedralIR.codegen.xtend2.BaseCodeUnit*"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.xtext.xbase.source.uri" value="platform:/resource/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseCodeUnit.xtend"/>
<attrib name="org.eclipse.jdt.debug.stratum" value="Xtend"/>
<attrib name="charEnd" value="1212"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.sourceName" value="BaseCodeUnit.xtend"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:BaseCodeUnit.xtend [line: 48]"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseCompilationUnit.xtend" type="1"/>
<marker charStart="1233" lineNumber="37" type="org.eclipse.jdt.debug.javaStratumLineBreakpointMarker">
<attrib name="charStart" value="1233"/>
<attrib name="org.eclipse.jdt.debug.pattern" value="org.polymodel.polyhedralIR.codegen.xtend2.BaseCompilationUnit*"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.xtext.xbase.source.uri" value="platform:/resource/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseCompilationUnit.xtend"/>
<attrib name="org.eclipse.jdt.debug.stratum" value="Xtend"/>
<attrib name="charEnd" value="1280"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.sourceName" value="BaseCompilationUnit.xtend"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:BaseCompilationUnit.xtend [line: 37]"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseFunction.xtend" type="1"/>
<marker charStart="2097" lineNumber="67" type="org.eclipse.jdt.debug.javaStratumLineBreakpointMarker">
<attrib name="charStart" value="2097"/>
<attrib name="org.eclipse.jdt.debug.pattern" value="org.polymodel.polyhedralIR.codegen.xtend2.BaseFunction*,org.polymodel.polyhedralIR.codegen.xtend2.StateOfLoop*"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.xtext.xbase.source.uri" value="platform:/resource/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseFunction.xtend"/>
<attrib name="org.eclipse.jdt.debug.stratum" value="Xtend"/>
<attrib name="charEnd" value="2140"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.sourceName" value="BaseFunction.xtend"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:BaseFunction.xtend [line: 67]"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
<breakpoint enabled="true" persistant="true" registered="true">
<resource path="/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseFunction.xtend" type="1"/>
<marker charStart="3463" lineNumber="94" type="org.eclipse.jdt.debug.javaStratumLineBreakpointMarker">
<attrib name="charStart" value="3463"/>
<attrib name="org.eclipse.jdt.debug.pattern" value="org.polymodel.polyhedralIR.codegen.xtend2.BaseFunction*,org.polymodel.polyhedralIR.codegen.xtend2.StateOfLoop*"/>
<attrib name="org.eclipse.jdt.debug.core.suspendPolicy" value="2"/>
<attrib name="org.eclipse.xtext.xbase.source.uri" value="platform:/resource/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseFunction.xtend"/>
<attrib name="org.eclipse.jdt.debug.stratum" value="Xtend"/>
<attrib name="charEnd" value="3477"/>
<attrib name="org.eclipse.debug.core.enabled" value="true"/>
<attrib name="org.eclipse.jdt.debug.core.sourceName" value="BaseFunction.xtend"/>
<attrib name="org.eclipse.jdt.debug.core.installCount" value="0"/>
<attrib name="message" value="Line breakpoint:BaseFunction.xtend [line: 94]"/>
<attrib name="org.eclipse.debug.core.id" value="org.eclipse.jdt.debug"/>
<attrib name="workingset_name" value=""/>
<attrib name="workingset_id" value="org.eclipse.debug.ui.breakpointWorkingSet"/>
</marker>
</breakpoint>
</breakpoints>
```

## Import breakpoints into Eclipse

In Eclipse, open the Debug perspective and navigate to the “Breakpoints” tab.
Right click and select “Import Breakpoints…” and browse to the file created above.