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
Then create an alphabets (`.ab`) file, we’ll call it `main.ab` here with the following:
```
// main.ab
affine main {N | N>5}
input
	float A {i,j | 0<=i,j<N};
	float B {i,j | 0<=i,j<N};

output
	float C {i,j | 0<=i,j<N};
	
let
	C[i,j] = reduce(+, (i,j,k->i,j), A[i,k] * B[k,j]);
.
```
And create a compiler script (`.cs`) file, we’ll call it `main.cs` here with the following:
```
# main.cs
prog = ReadAlphabets("main.ab");
system = "main";
outDir = "out";

generateScheduledCode(prog, system, outDir);
```