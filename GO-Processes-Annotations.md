The full annotation of the top levels processes in the Gene Ontology, using the notions of homeomericity, cumulativity, telicity, and instantaneity.

Remark: The annotations presented in this document are **(Still a Work in Progress!!)** Not only they are subject to change and revision at any time, but we will be also annotating more processes.

![assss](http://www.jarrar.info/Photos/photo.jpg)
.

### Metabolic Process:
> The chemical reactions and pathways, including anabolism and catabolism, by which living organisms transform chemical substances. Metabolic processes typically transform small molecules, but also include macromolecular processes such as DNA repair and replication, and protein synthesis and degradation. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No| Not every temporal part of it (e.g., catabolism) alone is a metabolic process|
|**Cumulative**| Yes| Two metabolic processes together are a metabolic process.|
|**Telic**| No | It does not have a natural ending or a change that causes it to stop, it goes on.|
|**Instantaneous**| No | A Metabolic process unfolds over time without having a peak moment or a certain change at which the process is considered to be done and before that is not done.|

.

### Growth:
> The increase in size or mass of an entire organism, a part of an organism or a cell. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| Yes| Every temporal part of a growth is a growth process.|
|**Cumulative**| Yes| Two processes of growth together are a growth process.|
|**Telic**| No | It does not have a natural ending or a change that causes it to stop growing, a Growth goes on.|
|**Instantaneous**| No | A Growth process unfolds over time without having a phase or a certain change at which the process is considered to be done and before that is not done.|

.

### Developmental Process:
> A biological process whose specific outcome is the progression of an integrated living unit: an anatomical structure (which may be a subcellular structure, cell, tissue, or organ), or organism over time from an initial condition to a later condition. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| Yes| Every temporal part of a developmental process is a developmental process.|
|**Cumulative**| Yes| Two processes of development together are a developmental process.|
|**Telic**| No | It does not have a natural ending or a change that causes it to stop Developing, it goes on.|
|**Instantaneous**| No | A Developmental process unfolds over time without having a certain phase at which the process is considered to be done and before that is not done.|

.

### Reproduction:
> The production of new individuals that contain some portion of genetic material inherited from one or more parent organisms. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No| Not every temporal part of a reproduction (e.g., cell division) alone is a reproduction.|
|**Cumulative**| No| Two reproduction processes together cannot be a reproduction.|
|**Telic**| Yes | It ends naturally when the new individual is produced. Remark that this is a tricky case, as whether Reproduction is Telic or Instantaneous?! This is because the point at which the new individual is produced might be considered a peak phase! However, the reproduction starts when a cell starts to divide and ends when a new individual is produced. Such a process takes time, and if the process is stopped at a time before the production of the new individual, can we say that it was a reproduction process? The answer is Yes, so it is a telic process - not a instantaneous process. For an instantaneous process, the part of the process before the peak phase is not of the same type.#.|
|**Instantaneous**| No | A reproduction process unfolds over time without having a peak phase or a certain change at which the process is considered to be reproduction and before that is not reproduction.|

.

### Biological Adhesion:
> The attachment of a cell or organism to a substrate, another cell, or other organism. Biological adhesion includes intracellular attachment between membrane regions. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No| A cell moving towards another cell, which is a temporal part of adhesion, is not itself an adhesion.|
|**Cumulative**| No| Two processes of adhesion cannot be summed up to make one adhesion.|
|**Telic**| No | It stops natural when (the stiknes phase) happens|
|**Instantaneous**| Yes | There is a peak phase (the strong sticking of cells) at which the process is considered done, and all temporal parts before this peak phase are not themselves adhesion.|

.

### Cell Aggregation:
> The clustering together and adhesion of initially separate cells to form an aggregate. Examples include the clustering of unicellular organisms or blood cells in suspension and the condensation of mesenchymal cells during cartilage formation. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No| Cells movement towards each other, which is a temporal part an aggregation, is not itself an aggregation.|
|**Cumulative**| Yes| Two aggregations together are an aggregation.|
|**Telic**| No | Cells can continue aggregating and no point at which the aggregation will naturally stop.|
|**Instantaneous**| No | A Cell Aggregation unfolds over time without having a certain phase at which the process is considered to be done and before that is not done.|
.

### Pigmentation:
> The accumulation of pigment in an organism, tissue or cell, either by increased deposition or by increased number of cells. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No| The process of pigment or cells moving towards each other, which is a temporal part of pigmentation, is not itself a pigmentation process.|
|**Cumulative**| Yes| Two pigmentations together are a pigmentation.|
|**Telic**| No | Pigment can continue accumulating and no point at which the accumulation will naturally stop .|
|**Instantaneous**| No | A Pigmentation process (accumulation of pigment) unfolds over time without having a certain phase at which the process is considered to be done and before that is not done.|
.

### Cellular component organization or biogenesis:
> A process that results in the biosynthesis of constituent macromolecules, assembly, arrangement of constituent parts, or disassembly of a cellular component. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No| Some temporal parts of a cellular component organization process (e.g. cellular components coming close to each other) is not itself a cellular component organization process.|
|**Cumulative**| Yes| Two Cellular component organization processes can be combined together are a (one) cellular component organization.|
|**Telic**| Yes | it ends naturally when the arrangment is finished.|
|**Instantaneous**| No | A Cellular Component Organization process unfolds over time without having a certain phase at which the process is considered to be Organization and before that is not Organization.|
.

### Localization:
> Any process in which a cell, a substance, or a cellular entity, such as a protein complex or organelle, is transported, tethered to or otherwise maintained in a specific location. In the case of substances, localization may also be achieved via selective degradation. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No| There some temporal parts of localization (e.g., checking whether something is at target location) alone, is not itself a localization.|
|**Cumulative**| No | Two processes of localization cannot be summed up to make a localization?! #|
|**Telic**| Yes | It ends naturally when a cell is localized at a specific place, and before reaching this end, the previous sub-process are a localization #.|
|**Instantaneous**| No | A Localization process unfolds over time without having a certain phase at which the process is considered to be Localization and before that is not Localization#.|
.

### Single-organism Transport:
> The directed movement of substances (such as macromolecules, small molecules, ions) into, out of or within a cell, or between cells, or within a multicellular organism by means of some agent such as a transporter or pore,   a single organism. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| Yes| Every temporal part of the transportation process of an organism into another location is itself a transportation process.|
|**Cumulative**| Yes| Two transportations of an organism can be combined together to make one transportation. For example, if we transport a substance from location A to location B, then from location B to location C, both transportations is a transportation from A to C.|
|**Telic**| Yes | It has a natural ending (when reaching the target location). But reaching a target location is a process or a process boundary?!! See the note below.|
|**Instantaneous**| No | An Organism Transport process unfolds over time without having a certain phase at which the process is considered to be Transport and before that is not Transport. Every part of it is Transport.|

#Note: Although telic processes are typically not homeomeric, but this is an illustration that it is not always the case, or it is not always obvious. The reason is that the ending of the process (reaching the target location) seems a boundary, rather than a process. Thus, if it really a boundary (at zero-time) then the process is homeomeric, otherwise it is not.

.

### Locomotion:
> Self-propelled movement of a cell or organism from one location to another. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| Yes| Every temporal part of self-propelled movement process is itself a self-propelled movement.|
|**Cumulative**| Yes| The sum of two self-propelled movements is a self-propelled movement.|
|**Telic**| No | No natural ending, it can continue forever.|
|**Instantaneous**| No | An Locomotion process unfolds over time without having a certain phase at which the process is considered to be Locomotion and before that is not Locomotion. Every part of it is Locomotion|

.

### Immune system process:
> Any process involved in the development or functioning of the immune system, an organismal system for calibrated responses to potential internal or invasive threats. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No| There are some temporal parts of an immune system process (e.g. the first half of the detection of a threat) is not itself an immune system process.|
|**Cumulative**| Yes| Two immune system processes can be combined together and this combination is an immune system process.|
|**Telic**| Yes | It has a natural ending (when the threat ends).|
|**Instantaneous**| No | An Immune system process unfolds over time without having a certain phase at which the process is considered to be done and before that is not done. |

.

### Biological Regulation:
> Any process that modulates a measurable attribute of any biological process, quality or function. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No | The are some temporal parts of a regulation process (e.g. when starting to increase a rate) is not alone a regulation process.|
|**Cumulative**| Yes | The sum of two regulation processes is a regulation process!!.|
|**Telic**| No | Although it should naturally end when a rate/frequency is reached, but in a biological system the process is meant to be a continues process - to keep montering and modulating.|
|**Instantaneous**| No | There are no peak phases at which the process is Regulation and before that is not Regulation|
.

### Cell Killing:
> Any process in an organism that results in the killing of its own cells or those of another organism, including in some cases the death of the other organism. Killing here refers to the induction of death in one cell by another cell, not cell-autonomous death due to internal or other environmental conditions. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0001906)

||||
|:---|:---:|:----|
|**Homeomeric**| No| Not every temporal part of a cell killing (e.g. when starting to produce a cytotoxic material) is not alone a cell killing process.|
|**Cumulative**| No| Two cell killings are two killings, they cannot be summed up to a killing. However, if Cell Killing is meant to be the killing of many cells (e.g., killing all/most bacteria in my body, not killing one single cell), then the process is Cumulative, because the killing of 1500 bacteria cells and the killing of 200 cells are together a cell killing!!#|
|**Telic**| Yes | It naturally ends when a (cell dies). Also, in case the process means (killing many cells) it naturally ends when most of the cells die. Notice that a cytotoxic material might be produced on virus in order to kill it but this virus does not die, the process can be still called killing even the death does not happen.|
|**Instantaneous**| No | It has no peak phase at which the process is considered killing and before that is not killing. Notice the (the death phase of cell) is not a peak phase, it is only an ending. The temporal parts of a killing (before a death) are killing. |

.

### Signaling:
> The entirety of a process in which information is transmitted within a biological system. This process begins with an active signal and ends when a cellular response has been triggered. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| Yes!!| #Although some parts of a signaling process (e.g. changing the rate or frequency) does not seem to be itself a signaling process, however, since we consider (the entirety) to be a signaling process then we may also look at each part of it to be signaling. i.e., we (consider) it signaling because signaling itself is by consideration.|
|**Cumulative**| Yes| Two processes of signaling summed up together are a signaling process.|
|**Telic**| Yes | It has a natural ending (when a response is triggered) |
|**Instantaneous**| No | A Signaling process unfolds over time without having a certain phase at which the process is considered to be done and before that is not signaling. |


.

### Response to Stimulus:
> Any process that results in a change in state or activity of a cell or an organism (in terms of movement, secretion, enzyme production, gene expression, etc.) as a result of a stimulus. The process begins with detection of the stimulus and ends with a change in state or activity or the cell or organism. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No!| It depends on the response, some responses are be homeomeric (e.g. moving a hand), others are not (e.g., itching)!!|
|**Cumulative**| Yes!| A response and another response are two responses, and they do not together make one response, however in case they are responses to the same exact stimulus process then both can be one (e.g., longer, or complex) response!!|
|**Telic**| Yes | It has a natural ending (when a "change in state" happens).|
|**Instantaneous**| No | A Response to Stimulus unfolds over time without having a certain phase at which it is considered to be done (i.e., a response) and before that is not response. |

.

### Behavior:
> The internally coordinated responses (actions or inactions) of whole living organisms (individuals or groups) to internal or external stimuli. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No!| It depends on the response, some responses are be homeomeric (e.g. moving a hand), others are not (e.g., itching)!!|
|**Cumulative**| Yes!| Two behavioral processes (e.g., speaking loudly) together are a behavior!!|
|**Telic**| Yes | It has a natural ending (when a "change in state" happens).|
|**Instantaneous**| No | A Behavior unfolds over time without having a certain phase at which it is considered to be done (i.e., a Behavior) and before that is not Behavior. |

.

### Acquisition of nutrients from other organism during symbiotic interaction:
> The production of structures and/or molecules in an organism that are required for the acquisition and/or utilization of nutrients obtained from a second organism, where the two organisms are in a symbiotic interaction. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No| Some parts of an acquisition of nutrients process (e.g. production of structure) is not itself an acquisition of nutrients process.|
|**Cumulative**| Yes| Two processes of acquisition of nutrients can be combined and this combination is also an acquisition of nutrients process.|
|**Telic**| Yes | It has a natural ending (when it gets nutrients from the other organisms).|
|**Instantaneous**| No | An Acquisition of nutrients process unfolds over time without having a certain phase at which it is considered to be done (i.e., Acquisition) and before that is not Acquisition. |

.

### Feeding on or from other organism:
> The process of consuming the whole or part of another organism for the purposes of nutrition. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| Yes| Every part of such a feeding process is a feeding process. Imagine an insect coming to your skin, her feeding from your blood starts when she starts sucking your blood and ends when she stope sucking, and so every temporal part of sucking (i.e., feeding) is sucking. |
|**Cumulative**| Yes| Two such feedings processes (e.g., an insect sucking blood from me) together are a feeding process!!|
|**Telic**| No | No natural ending, it can continue forever.|
|**Instantaneous**| No | Such a Feeding process unfolds over time without having a certain phase at which it is considered to be done (i.e., Feeding) and before that is not Feeding.|

.

### Carbohydrate utilization:
> A series of processes that forms an integrated mechanism by which a cell or an organism detects the depletion of primary carbohydrate sources,usually glucose, and then activates genes to scavenge the last traces of the primary carbohydrate source and to transport and metabolize alternate carbohydrate sources. The utilization process begins when the cell or organism detects carbohydrate levels, includes the activation of genes whose products detect, transport or metabolize carbohydrates, and ends when the carbohydrate is incorporated into the cell or organism metabolism. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No| There are some parts of a Carbohydrate utilization process (e.g. detection of carbohydrate levels) is not itself a Carbohydrate utilization process.|
|**Cumulative**| Yes| Two Carbohydrate utilization processes can be combined together and this combination is also a Carbohydrate utilization.|
|**Telic**| Yes | It has a natural ending (when the carbohydrate is incorporated into the cell or organism metabolism).|
|**Instantaneous**| No | A Carbohydrate Utilization unfolds over time without having a certain phase at which it is considered to be done (i.e., Utilization) and before that is not Utilization. |

.

### Carbon Utilization:
> A series of processes that forms an integrated mechanism by which a cell or an organism detects the depletion of primary carbon sources and then activates genes to scavenge the last traces of the primary carbon source and to transport and metabolize alternative carbon sources such as carbon dioxide or carbonic acid. The utilization process begins when the cell or organism detects carbon levels, includes the activation of genes whose products detect, transport or metabolize carbon-containing substances, and ends when carbon is incorporated into the cell or organism metabolism. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No| There are some parts of a Carbon utilization process (e.g. detection of carbohydrate levels) is not itself a Carbon utilization process.|
|**Cumulative**| Yes| Two Carbon utilization processes can be combined together and this combination is also a Carbon utilization.|
|**Telic**| Yes | It has a natural ending (when carbon is incorporated into the cell or organism metabolism).|
|**Instantaneous**| No | A Carbon Utilization unfolds over time without having a certain phase at which it is considered to be done (i.e., Utilization) and before that is not Utilization. |

.

### Nitrogen Utilization:
> A series of processes that forms an integrated mechanism by which a cell or an organism detects the depletion of primary nitrogen source, usually ammonia, and then activates genes to scavenge the last traces of the primary nitrogen source and to transport and metabolize alternative nitrogen sources. The utilization process begins when the cell or organism detects nitrogen levels, includes the activation of genes whose products detect, transport or metabolize nitrogen-containing substances, and ends when nitrogen is incorporated into the cell or organism's metabolism. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No| There are some parts of a Nitrogen utilization process (e.g. detection of carbohydrate levels) is not itself a Nitrogen utilization process.|
|**Cumulative**| Yes| Two Nitrogen utilization processes can be combined together and this combination is also a Nitrogen utilization.|
|**Telic**| Yes | It has a natural ending (when nitrogen is incorporated into the cell or organism's metabolism).|
|**Instantaneous**| No | A Nitrogen Utilization unfolds over time without having a certain phase at which it is considered to be done (i.e., Utilization) and before that is not Utilization. |

.

### Phosphorus Utilization:
> A series of processes that forms an integrated mechanism by which a cell or an organism detects the depletion of primary phosphorus source and then activates genes to scavenge the last traces of the primary phosphorus source and to transport and metabolize alternative phosphorus sources. The utilization process begins when the cell or organism detects phosphorus levels, includes the phosphorus-containing substances, and ends when phosphorus is incorporated into the cell or organism's metabolism. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No| There are some parts of a Phosphorus utilization process (e.g. detection of carbohydrate levels) is not itself a Phosphorus utilization process.|
|**Cumulative**| Yes| Two Phosphorus utilization processes can be combined together and this combination is also a Phosphorus utilization.|
|**Telic**| Yes | It has a natural ending (when phosphorus is incorporated into the cell or organism's metabolism).|
|**Instantaneous**| No | A Phosphorus Utilization unfolds over time without having a certain phase at which it is considered to be done (i.e., Utilization) and before that is not Utilization. |

.

.

.

### Process:
> The. [Read more..](http://amigo.geneontology.org/amigo/term/GO:0008152)

||||
|:---|:---:|:----|
|**Homeomeric**| No| .|
|**Cumulative**| No| .|
|**Telic**| No | .|
|**Instantaneous**| No | .|
