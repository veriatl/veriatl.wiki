# Overview
VeriATL is an Eclipse-plugin for the ATL language. It allows user to develop ATL program following deductive design-by-contract paradigm: once the users specify correctness of program via contracts, they can statically check whether the developed program meets the correctness criteria anytime during development, without running the code / preparing test cases.

# Installation
0. Download EMF (2018-09), ATL EMFTVM (4.1) and Xtend (2.20.0) as prequisites.
1. Download latest update site of VeriATL from [Github Release](https://github.com/veriatl/VeriATL/releases).
2. In Eclipse, goto Help -> Install New Software -> Add -> Archive -> Choosing the download archive -> Select VeriATL from Category -> Finish.
3. Once installed, making sure VeriATL appears in the plugin-list of Eclipse.

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/veriatl.install.check.PNG"></kbd>

# Manual

This manual will walk you thorugh some of the main features of VeriATL. 

The example we used is a transformation from hierarchical state machines to flatterned ones, where compositional states are removed and transitions are re-organized.

Example: 
* [HSMmodel](https://github.com/veriatl/VeriATL/wiki/images/manual.example.hsm.pdf)
* [FSMmodel](https://github.com/veriatl/VeriATL/wiki/images/manual.example.fsm.pdf)

`[*] Complete Code for this tutorial can be found at:` 
[here](https://github.com/veriatl/VeriATL/wiki/examples/HSM2FSM.zip)

## Design Model Transformation by Contract

######  Create an ATL project

To start with, we create a container ATL project that hosts our development.

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/manual.atl.proj.create.PNG"></kbd>

`[*] If you don't see this perspective. Check Installation Section on this page`

`[*] Make sure the created project has ATL nature`

######  Create Metamodels

Model Transformation is specified over source and target metamodels. Let us create them first. 

In this example, our source metamodel is hierarchical state machine, and target model is flattened state machine.

Lets create two files `HSM.ecore` and `FSM.ecore` for source and target metamodels.

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/manual.metamodel.create.PNG"></kbd>


######  Create OCL specification

Following design-by-contract paradigm, we first specify, using OCL expressions, about what are the behaviors our model transformation needs to have.

Lets create a file `HSM2FSMContracts.atl` to host all contracts for our model transformation.

`[*] make sure -- @atlcompiler emftvm at the top of HSM2FSMContracts.atl`

Then, we specify contracts about input/output behaviors of our model transformation.

Input behaviors, that specify what kind of input models that model transformation can be applied on, are expressed in preconditions, e.g.

```
--@pre
helper context HSM!StateMachine def: unique_hsm_sm_names(): Boolean = 
  HSM!StateMachine.allInstances()->forAll(s1,s2 | s1<>s2 implies s1.name<>s2.name);
```

Here, we specifies that all hierarchical state machines have unique names. 

`[*] Precondition need to annotated with @pre before helper classifier in contract`

Output behaviors, that specify what kind of output models that model transformation are promised to produce, are expressed in postconditions, e.g.

```
--@post
helper context FSM!StateMachine def: unique_hsm_sm_names(): Boolean = 
  HSM!StateMachine.allInstances()->forAll(s1,s2 | s1<>s2 implies s1.name<>s2.name);
```

Here, we specifies that all flattened state machines should have unique names. 

`[*] Postconditions need to annotated with @post before helper classifier in contract`

######  Create ATL program

Next, we start to develop model transformation that aims to fulfill our contracts.

Lets create a file `HSM2FSM.atl` to host transformation logic

`[*] make sure -- @atlcompiler emftvm at the top of HSM2FSM.atl`

```
-- @atlcompiler emftvm
module HSM2FSM;
create OUT : FSM from IN : HSM;

rule SM2SM { 
    from sm1 : HSM!StateMachine
    to sm2 : FSM!StateMachine ( name <- sm1.name)
}
...
```

For example, here we using `SM2SM` rule simply copies source state machine to the target model (initialized with the same name).

## Static Verification of Model Transformation

We might want to immediately comprehence whether `SM2SM` in `HSM2FSM` model transformation satifies the contracts developed earlier. One of the main goal of VeriATL is to quickly and statically achieve this.

VeriATL can be found when user create a new `run configurations ...`.

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/manual.veriatl.config.PNG"></kbd>

###### Code Generation

In the new configuration, first fill in setup arguments accordingly.

In verification mode group, select `genBoogie` option, and click `Apply`, and hit `Run`.

If successful, the following text would show in `Console`.

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/manual.veriatl.gen.PNG"></kbd>

In addition, you would find new folder/files under your project `root/`, e.g. 

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/manual.veriatl.gen.tree.PNG"></kbd>

`[*] redo code generation on every verification attempt`

###### Static Verification

After code generation, performing static verification can be done simply by selecting `verify` option in verification mode group, and choose the name of particular postcondition that user want to verify in `Contract` group, and then click `Apply`, and hit `Run`.

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/manual.veriatl.verify.config.PNG"></kbd>

`[*] fill in *all* in `Contract` group if want to verify all postconditions`

If successful, the verification result would show in `Console`.

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/manual.veriatl.verify.result.PNG"></kbd>

###### Incremental Static Verification

To speed up verification process, VeriATL supports incremental verification mode. That means if your modify your model transformation rule, VeriATL can compute which postconditions are not affected by this change, and only incrementally verify affected ones.

You can enable this experimental feature by choosing `enable` from `incremental verification option` group, and specifying which model transformation `rule name` has been changed since last modification, and click `Apply`, and hit `Run`.

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/manual.veriatl.inc.config.PNG"></kbd>

If successful, the re-verification result would show in `Console`.

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/manual.veriatl.inc.result.PNG"></kbd>

Notice that in this re-verification, some of postcondition directly reuse the cache result, because VeriATL determines that their result are not affeced by modified rule. 

`[*] do not forget to redo code generation on every verification attempt`

## Debugging Transformation

Sometimes verifcation fails on a postcondition, we might want to debug in the source code which rule caused the problem.

VeriATL supports debugging mode, which using natural deduction (as in logic sense) to try to pinpoint the guilty rules that cause the bug.

You can enable this experimental feature by choosing `debug` from `verification mode` group, and specify the postcondition name user want to debug in `Contract` group. In this example, fill in postcondition name `fsm_transition_src_multi_lower`, and click `Apply`, and hit `Run`.

`[*] currently, VeriATL does not support debug all postconditions`

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/manual.veriatl.debug.config.PNG"></kbd>

If successful, the debug result would show in `Console`.

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/manual.veriatl.debug.result.PNG"></kbd>

How to read this result? It means that VeriATL detects that the reason postcondition cannot be verified is because of `case0001`. User can find this case in `ROOT_PROJ/Sub-goals/TARGET_POST/caseXXXX`

<kbd><img src="https://github.com/veriatl/VeriATL/wiki/images/manual.veriatl.debug.case.PNG"></kbd>

Open the case in a text editor, it will show which rules are related to the bug. 

