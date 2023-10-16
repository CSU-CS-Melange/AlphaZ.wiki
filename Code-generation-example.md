This page illustrates the main execution path in the AlphaZ source code during code generation.
We use the simplest vanilla matrix multiplication program as the working example.

# Prereqs

This assumes you have a working instance of Eclipse up and running and the AlphaZ plugin installed and the AlphaZ source imported.

## Set up Eclipse

You can do this with the following.
Clone the repo with:
```
$ git clone git@github.com:CSU-CS-Melange/AlphaZ.git
```
Run the [`make-bundle.sh`](https://github.com/CSU-CS-Melange/AlphaZ/blob/main/scripts/make-bundle.sh) to build an Eclipse instance for your particular target platform with:
```
$ cd AlphaZ
$ ./scripts/make-bundle.sh linux-x86
```
This will create an Eclipse instance in a new subdirectory called `eclipse` with all of the necessary dependencies installed.
(Note you can make a bundle for Mac by passing `mac-x86` or `mac-aarch64` to the script instead and it will create an Eclipse.app instance under a new subdirectory called `alphaz-bundle`)

## Import AlphaZ source

Launch Eclipse and do the following:

1. File > Import… > General > Existing Projects into Workspace > click Next
1. Select root directory > Browse to the repo root directory > browse to the [`bundles`](https://github.com/CSU-CS-Melange/AlphaZ/tree/main/bundles) subdirectory
1. In the list of projects now populated in the window > Deselect All
1. Select the following 4 projects
* `edu.csu.melange.alphaz.commands.scripts.mde`
* `edu.csu.melange.alphaz.mde`
* `org.polymodel.polyhedralIR`
* `org.polymodel.polyhedralIR.codegen`

There are many other bundles in the AlphaZ source tree, but these are the most important ones and contain the majority of the execution path used in code generation.

### Confirm that there are no compilation errors

You may see errors on Tom files (files ending with `.t`).
This is likely because Eclipse has not yet been able to index them.
You may need to do the following:
1. Navigate to Eclipse Preferences > Tom
1. Click the "Find all .tom files in current workspace” button to populate the display window
1. Apply and Close
1. Project > Clean to do a full rebuild

## Create simple alphabets program

In Eclipse, make a new blank project in your workspace.
Then create an alphabets (`.ab`) file, we’ll call it `matmult.ab` here with the following:
```
// matmult.ab
affine matmult {N | N>5}
input
	float A {i,j | 0<=i,j<N};
	float B {i,j | 0<=i,j<N};

output
	float C {i,j | 0<=i,j<N};
	
let
	C[i,j] = reduce(+, (i,j,k->i,j), A[i,k] * B[k,j]);
.
```
And create a compiler script (`.cs`) file, we’ll call it `matmult.cs` here with the following:
```
# matmult.cs
prog = ReadAlphabets("matmult.ab");
system = "matmult";
outDir = "out";

generateScheduledCode(prog, system, outDir);
```

# Start stepping

The best way to get a sense for how AlphaZ does what it does is to simply set a breakpoint and start stepping through the code line by line (in a breadth first manner).
Recall that the way to invoke AlphaZ is via compiler scripts.
Any command that you can write inside a compiler script (e.g., ReadAlphabets, generateScheduledCode, etc) has a corresponding class in [`edu.csu.melange.alphaz.commands.scripts.mde`](https://github.com/CSU-CS-Melange/AlphaZ/tree/main/bundles/edu.csu.melange.alphaz.commands.scripts.mde/src-gen/edu/csu/melange/alphaz/commands/scripts).
Each of these (script) classes call into one of the handful of main entry point classes in [`edu.csu.melange.alphaz.mde`](https://github.com/CSU-CS-Melange/AlphaZ/tree/main/bundles/edu.csu.melange.alphaz.mde/src-gen/alphaz/mde).

For example, when you run a compiler script that contains the `ReadAlphabets` command, Eclipse calls into [`edu.csu.melange.alphaz.commands.scripts.ReadAlphabets`](https://github.com/CSU-CS-Melange/AlphaZ/blob/main/bundles/edu.csu.melange.alphaz.commands.scripts.mde/src-gen/edu/csu/melange/alphaz/commands/scripts/ReadAlphabets.java#L13) which in turn calls into the [`alphaz.mde.Basic:ReadAlphabets` function](https://github.com/CSU-CS-Melange/AlphaZ/blob/main/bundles/edu.csu.melange.alphaz.mde/src-gen/alphaz/mde/Basic.java#L212).
If you want to debug the ReadAlphabets script command for example, then you would want to set a break point in one of these java files.
You can't set break points in the compiler scripts themselves, only on the java (or xtend) code into which they call.

The mapping between a compiler script command and its corresponding script class is defined in the [`edu.csu.melange.alphaz.commands.scripts.mde/plugin.xml` file](https://github.com/CSU-CS-Melange/AlphaZ/blob/main/bundles/edu.csu.melange.alphaz.commands.scripts.mde/plugin.xml).
For example, the name `generateScheduledCode` starting with a lower-case “g” as used in the compiler script above is linked to the [`edu.csu.melange.alphaz.commands.scripts.GenerateScheduledCode`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/edu.csu.melange.alphaz.commands.scripts.mde/src-gen/edu/csu/melange/alphaz/commands/scripts/GenerateScheduledCode.java) class.

The high level flow is like this:  
`edu.csu.melange.alphaz.commands.scripts.mde` -> `edu.csu.melange.alphaz.mde` -> `org.polymodel.polyhedralIR` -> `org.polymodel.polyhedralIR.codegen`

## High-level execution path

This section highlights the main pieces that get called during code generation.

Set a break point in [`alphaz.mde.CodeGen:generateScheduledCode#L54`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/edu.csu.melange.alphaz.mde/src-gen/alphaz/mde/CodeGen.java#L54).
Right click the compiler script file and select “Debug As > Compiler Script”.
Execution will be caught on this breakpoint.

The primary points of interest are listed below.
You can optionally [import breakpoints](https://github.com/CSU-CS-Melange/AlphaZ/wiki/Code-generation-example-(breakpoints)) to automatically set everything.

* [`alphaz.mde.CodeGen:generateScheduledCode#L54`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/edu.csu.melange.alphaz.mde/src-gen/alphaz/mde/CodeGen.java#L54)
* [`org.polymodel.polyhedralIR.polyIRCG.generator.C:systemCodeGenenration#L119`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/C/ScheduledC.java#L119)
* [`org.polymodel.polyhedralIR.polyIRCG.generator.C.CodeGeneratorTemplateForC:generate#L66`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/C/CodeGeneratorTemplateForC.java#L66) - call to preprocessing to set up things like parallel dims, ordering dimensions, space-time maps, and change of basis, etc
* [`org.polymodel.polyhedralIR.polyIRCG.generator.C.CodeGeneratorTemplateForC:generationPreProcessing#L485`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/C/ScheduledC.java#L485) - change of basis call to reflect space-time maps (if no maps are specified then the identity is used)
* [`org.polymodel.polyhedralIR.polyIRCG.generator.C.CodeGeneratorTemplateForC:generate#L77`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/C/CodeGeneratorTemplateForC.java#L77)
* [`org.polymodel.polyhedralIR.polyIRCG.generator.PolyIRCodeGen:generate#L72`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/PolyIRCodeGen.java#L72) - call to Xtend codegen module
* [`org.polymodel.polyhedralIR.codegen.xtend2.Xtend2CodeGen:generate#L42`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/Xtend2CodeGen.java#L42) - main Xtend codegen entry point, creates an injector based on which type of codegen is specifed (e.g., scheduledCode, WriteC, etc)
* [`org.polymodel.polyhedralIR.codegen.xtend2.BaseCompilationUnit:generate#L37`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseCompilationUnit.xtend#L37) - top level Xtend template file
* [`org.polymodel.polyhedralIR.codegen.xtend2.BaseCodeUnit:generate#L21`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseCodeUnit.xtend#L21) - Xtend template file for the main system `*.c` file, you’ll see all of the code sections like  adding include statments, macro definitions, other declarations, etc
* [`org.polymodel.polyhedralIR.codegen.xtend2.BaseCodeUnit:generate#L48`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseCodeUnit.xtend#L48) - the call to the main function code (i.e., the `matmult` function that gets created in `matmult.c`
* [`org.polymodel.polyhedralIR.codegen.xtend2.BaseFunction:functionBody#L67`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseFunction.xtend#L67) - entry point into the main function code 
* [`org.polymodel.polyhedralIR.codegen.xtend2.BaseFunction:functionBody#L94`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseFunction.xtend#L94) - call to generate the function body code (i.e., the macro statement definitions and loops)
* [`org.polymodel.polyhedralIR.codegen.xtend2.BaseBody:code#L86`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseBody.xtend#L86)
* [`org.polymodel.polyhedralIR.codegen.xtend2.BaseBody:generateLoopNest#L110`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/templates/org/polymodel/polyhedralIR/codegen/xtend2/BaseBody.xtend#L110) - call to Cloog to generate the actual loops
* [`org.polymodel.polyhedralIR.polyIRCG.impl.LoopImpl:generateScop#L290`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/impl/LoopImpl.java#L290)
* [`org.polymodel.polyhedralIR.polyIRCG.generator.ScopGenerator:generateScop#L48`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/ScopGenerator.java#L48) - Cloog “scatterings” correpsond to the space-time map strings you can write in compiler scripts (e.g., “i,j->0,i+j,j”)
* [`org.polymodel.polyhedralIR.polyIRCG.generator.ScopGenerator:generateScop#L53`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/ScopGenerator.java#L53) - each statement gets its own scattering
* [`org.polymodel.polyhedralIR.polyIRCG.generator.ScopGenerator:generateScop#L93`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/ScopGenerator.java#L93) - given the list of statement scatterings, call to helper code to create the ISLUnionMaps and set up other context
* [`org.polymodel.polyhedralIR.polyIRCG.generator.PolymodelCodeGenFacility:generate#L92`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/PolymodelCodeGenFacility.java#L92)
* [`org.polymodel.polyhedralIR.polyIRCG.generator.PolymodelCodeGenFacility:generate#L98`](https://github.com/CSU-CS-Melange/AlphaZ/blob/aefe8dcd18822c38591abb4ee301cb33f8fce806/bundles/org.polymodel.polyhedralIR.codegen/src/org/polymodel/polyhedralIR/polyIRCG/generator/PolymodelCodeGenFacility.java#L98) - call to Cloog library that returns the string containing the loop code