# How-to-Prepare-for-D-PV-DY-A-00-with-a-PowerVault-ME5-Lab-Notebook
A request for 100.5 GiB arrives beside a maintenance ticket saying that a controller update has been uploaded. Before doing either job, what can you conclude from those two statements? One describes a requested quantity. The other describes an intermediate state. Neither tells you what has happened to the array.

Use CertQueen [D-PV-DY-A-00 exam questions](https://www.certqueen.com/D-PV-DY-A-00.html) to try the two notebook entries below before reading the explanations.

## Make each entry answer a question

Give each lab entry four fields: initial state, requested result, evidence, and remaining uncertainty. For capacity, write the unit next to every value and test the alignment arithmetically. For firmware, record what is available separately from what is active. The same notebook now handles a numerical question and an operational one.

Dell offers the PowerVault ME5 Assessment online in English and French. It assesses installation, configuration and administration. The outline groups all eight topics under PowerVault ME5 (100% coverage) and gives no separate weight to this topic.

## Review across all eight topics

Follow a volume from provisioning through protection, performance monitoring and expansion. Then follow a maintenance event through alerts, log collection, SupportAssist and upgrades. Some tasks belong on both lists. That overlap is useful: a firmware task can end with a log-collection decision even if the session began as upgrade practice.

## Work through the first case

An administrator uses PowerVault Manager to request a new virtual volume of 100.5 GiB. Virtual volume sizes are aligned to 4-MiB boundaries.

What is the expected result of this volume-creation request?

A. Exactly 100.5 GiB

B. It will be increased to the next higher 4-MiB boundary.

C. It will be decreased to the next lower 4-MiB boundary.

D. The operation will fail because the size is not a whole number.

Answer: A

**Explanation**

A is correct. Since 1 GiB equals 1024 MiB, 100.5 GiB equals 102,912 MiB. Dividing by the 4-MiB alignment unit gives exactly 25,728 units, so the requested size is already aligned and remains 100.5 GiB.

## Run a ten-minute notebook audit

Open an old entry and cover its conclusion. Could a colleague reproduce your decision from the recorded evidence? For the volume calculation, another reader needs both the requested size and the alignment unit. For the maintenance case, a timestamp without a state label is ambiguous. Correct the entry until someone else can repeat the calculation or identify the exact stage reached.

## Apply the reasoning to another case

An administrator has uploaded a new firmware bundle to a dual-controller Dell PowerVault ME5 ahead of a scheduled maintenance window. PowerVault Manager lists the existing bundle as Active and the new bundle as Installed /Not Active. Partner Firmware Update (PFU) retains its default Automatic setting. No qualified service technician has instructed a change.

A change coordinator proposes disabling PFU now, arguing that Automatic will otherwise put the uploaded bundle into service before the scheduled window.

Which two statements correctly assess this proposal and the later activation? (Choose 2.)

A. PFU can remain at Automatic while the new bundle awaits activation; its installed status does not mean it is in use.

B. PFU must be disabled while the new bundle awaits activation; the default setting overrides the inactive status.

C. When the new bundle is activated during the window, Automatic PFU copies and activates it on the partner controller.

D. When the new bundle is activated during the window, Automatic PFU copies it to the partner but requires separate manual activation there.

Answer: A, C

**Explanation**

A: Installing a bundle and activating it are separate operations. Installed /Not Active identifies a bundle available for activation, so Automatic PFU does not establish that the uploaded bundle is already in use.

C: During firmware activation, Automatic PFU handles both copying and activation on the partner controller.

## Take the reasoning back to the lab

| Review item | Evidence to retain | Follow-up question |
|---|---|---|
| Volume request | Size and units | Is it already aligned? |
| Firmware inventory | Available and active releases | Which release is running? |
| Protection change | Source and recovery copy | Which data will the host see? |

Use the last page as an index of mistakes. A unit error and a state error need different remedies. For the former, repeat the arithmetic with a nearby value and check whether the conclusion changes. For the latter, put two inventory snapshots in time order and label the transition between them. Record one new example only after you have solved it without the previous answer in view. The result is a notebook you can use during preparation for the Dell PowerVault ME5 Achievement and later when explaining a storage decision to another administrator.
