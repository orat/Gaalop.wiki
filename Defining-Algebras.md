Starting Gaalop for the first time, the conformal geometric algebra (5d) is used by default. However, Gaalop is able to
handle arbitrary algebras. It is able to read in built-in and external algebra definition files. 

## Built-in algebras

### Algebras for quanten computing simulation

Algebra definitions for quantum computing simulations depend on the number of qubits. That´s why the UI allows to specify the dimension of these algebras.

The newest algebra is called "Quantum Computing Algebra" - [QCA](https://arxiv.org/abs/2606.17621) and should be used. Only for compatiblity the older version "quantum register algebra" - [QRA](https://arxiv.org/pdf/2208.02608) is still there as build-in algebra. The even older algera "quantum bit algebra" - [QBA](https://doi.org/10.1007/978-3-030-70740-8_1) - the first step to work with quantum computing in Gaalop is not supported any more.

#### QCA

##### Example - Created algebra for one qubit

```
1, e0p, e0m, f1, f1T
e1p=1.0*f1+1.0*f1T,e1m=1.0*f1-1.0*f1T
1, e0p, e0m, e1p, e1m
e0p=1, eom=-1, eqp=1, e1m=-1
f1=0.5*e1p+0.5*e1m, f1T=0.5*e1p-0.5*e1m
```

## Defining your own algeba

If you want to integrate an additional algebra, create a directory with the algebra name. Create in this directory 2 files:
- definition.csv
- macros.clu

### Algebra definition file
The name of the file is "definition.csv" and it has the following content:
- set of all base vectors, starting with the base vector 1 and separated commas. This is baseVectorSet1.
- the basis transformation from baseVectorSet1 to baseVectorSet2 for each element of baseVectorSet2.
- set of all base vectors, starting with the base vector 1 and separated commas. This is baseVectorSet2.
- signature of the algebra in baseVectorSet1
- the basis transformation from baseVectorSet2 to baseVectorSet1 for each element of baseVectorSet1.

Line 2,3,5 can be empty, if no basis transformation exits.

The following shows an example for the conformal geometric algebra (5d):

```
1,e1,e2,e3,einf,e0
ep=0.5*einf-e0,em=0.5*einf+e0
1,e1,e2,e3,ep,em
e1=1,e2=1,e3=1,ep=1,em=-1
e0=0.5*em-0.5*ep,einf=em+ep
```
### Limitations
The base vectors must square to integer numbers smaller than 128, because these values are saved as one byte only numbers, see line 4 in the above code example.

### Macros
The macro-file has the name "macros.clu" and has to include all the macros of your geometric algebra, at least it must contain following macros:
- "createPoint" with the arguments x,y,z when using visualizer. It has to return the point representation of a point in your algebra, given
by the three coordinates x,y,z.
- "Dual" with the argument m. This macro has to return the dual of a multivector m. The macro is used from the dual operator too.

The following shows an example for the conformal geometric algebra (5d):

```
//Creates a point in N3 of three coordinates x,y,z
//args:
//x
//y
//z
createPoint = {
    _P(1)*e1+_P(2)*e2+_P(3)*e3+0.5*(_P(1)*_P(1)+_P(2)*_P(2)+_P(3)*_P(3))*einf+e0
}
```
### Usage
To integrate your geometric algebra in Gaalop, select in the Configuration Panel of Gaalop the tab "Algebra" and type in
the directory path of the now created directory.

After a restart of Gaalop, you should be able to select your algebra in the combobox "Algebra to use" at the right side of
the Gaalop window.

The userMacroFilePath property can be used for automatically integrating a user-specific macro file. These macros are
inserted at the beginning of each compiling CLUScript. If this property is empty, no user-specific macro file is used.

## Limitations
- The order of the basis blades in a blade is automatically generated. At the moment there is no possibility to change it. Therefore algebras defined e.g. like Eric Lengyel can not be declared in Gaalop. An extention of gaalop is planed.