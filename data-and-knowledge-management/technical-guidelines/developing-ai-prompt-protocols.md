---
description: Technical Guideline Series
---

# Developing AI Prompt Protocols

**Developed by Maral Dadvar**

**Reviewed by Aidin Niamir, Renske Gudde, Rainer Krug, Annabell Macphee and Tanara Renard-Truong**

_For enquiries, please contact_ [aidin.niamir@senckenberg.de](mailto:aidin.niamir@senckenberg.de)

Version 1.0

Date: 30 November 2026

DOI: [10.5281/zenodo.24673876](https://doi.org/10.5281/zenodo.24673876)

This technical guideline helps IPBES assessment experts and contributing authors apply the IPBES Data and Knowledge Management Policy<sup>\[1]</sup> and the IPBES Code of Practice on the Use of Artificial Intelligence<sup>\[2]</sup> when developing prompt protocols within the IPBES assessment processes. It sets out how to write, test and document prompts when undertaking an AI-assisted task. Whether the task involves a single prompt or a series of prompts, the protocol defines the different steps the experts have to consider and document, including the expectations of what the model should do, which inputs the expert has selected, what the model does, what output it is expected produce, and how authors will verify that output before using it.

##### 1. Decide whether to use AI

Consider using AI when it offers a clear benefit for a defined assessment task. State which task you want to outsource to AI, the benefit of doing so, and how you will judge whether the AI fulfilled the task successfully. Identify the part of the work you want the model to undertake and the decisions that require the authors’ judgement. Before proceeding, check that you can provide the information the model needs, that you are permitted to share it with the chosen tool, and that you can describe what a good result looks like and verify the output. The expert selects the data, references and knowledge on which the work may draw. If these are insufficient, the expert decides whether to provide further material or narrow the task.

In line with confidentiality rules set out in the Code of conduct for IPBES experts<sup>\[3]</sup>, IPBES assessment drafts, including preliminary results and conclusions, must remain confidential until approval by the Plenary. Before submitting a prompt, check what information its wording, examples and attachments would disclose. Use confidential assessment material only where the service and its data-handling arrangements are permitted for that use. This applies equally to AI features built into other software. If you are unsure, use public or fictitious material to develop the prompt and seek advice before proceeding with confidential material.

Compare the expected benefit with the effort needed to prepare inputs, write and test prompts, and review and correct the results. If a simpler method meets the same quality requirements with less effort, use that method. The person or team using AI remains responsible for the final result.

##### 2. Plan the prompt protocol

Write one protocol that links the task specification, the prompts, the expected output and the validation plan. Give it a version, identify the expert responsible for approving it, and state which part of the assessment it supports.

**System-level prompt**. Define the rules that apply throughout the task. List the permitted sources and carry that restriction through every step. Disable unrestricted web search and any connection that could retrieve material outside the designated sources by clearly including a sentence in the protocol that states unrestricted web search is not permitted  If the task requires an online source selected by the expert, limit retrieval to that source and record its version or access date. If the tool cannot be restricted as the task requires, choose a different setup. Define what counts as explicit evidence, whether inference is permitted and under what conditions, and what to return when evidence is insufficient. Where inference is permitted, require the output to distinguish what the source states from what has been inferred. For record-by-record work, define the unit of analysis and say whether records should be assessed independently. If the interface has no system-message field, include the shared rules with each task prompt.

**Task-level prompts**. Give each prompt a defined task or a small set of closely related tasks. Specify the applicable definitions, decision boundaries and expected result. Where categories or codes are used, give the allowed values and explain how to represent missing or ambiguous results. Check that task-level rules agree with the shared instructions.

**Input and output specification**. Identify the input version, format and, where relevant, stable identifiers and eligible fields. Specify the output format and how the result will be linked to its input. Keep the original input available for comparison. For a sequence of prompts, record which output becomes the input to the next step. Identify the validation sample and acceptance criteria prior to the production run. Disable unrestricted web searches. If the task requires an online source selected by the expert, limit retrieval to that source only, and record its version and access date.

**Multi-model workflows**. If a service uses multiple models to complete a task, explain which models may receive the prompt, source material, or intermediate outputs. Where possible, explain what each model contributes and how the service produces the final result. Apply the same source restrictions and confidentiality conditions at every step. If the service does not identify all the models or providers involved, note this in the protocol and ensure that the material can be shared under these conditions.

##### 3. Choose a prompting strategy and initial model settings

Choose a prompting strategy based on how much guidance the model needs and whether the task benefits from intermediate steps.

* **Zero-shot prompting** gives the model instructions without worked examples. Use it when the task, rules and expected output are straightforward to describe.
* **Few-shot prompting** adds a small number of worked examples showing an input and its expected output. Use it when rules are open to different interpretations or the output must follow a precise format. Distinguish examples that demonstrate the task from material the model may use as evidence.
* **Step-by-step prompting** breaks a task into ordered steps. Use it when the final result depends on several distinct operations or when an intermediate result would help an author locate an error. Ask for intermediate outputs that can be checked against the input or a known result.

Zero-shot and few-shot prompting describe whether the prompt includes examples. Either can be combined with step-by-step instructions. Pilot the strategy on a small set of representative and difficult inputs. Add examples or split the task into steps when the pilot reveals recurring errors that those changes could address.

**Execution and model settings**

A chat interface is suitable for drafting prompts and testing them interactively on a small sample. An application programming interface (API) is useful when the same protocol must be applied repeatedly or when inputs, settings and outputs need to be recorded systematically.

The settings you can adjust depend on the model and the interface. When writing the protocol, specify which of the following settings apply to the task and what values the person running the protocol should use.

* **Maximum output length** caps the length of the response. Allow enough space for a complete answer and check for truncation during the pilot.
* **Stop sequences** end generation when the model produces a specified sequence. Check that the sequence cannot also occur in the intended output.
* **Temperature** affects how strongly sampling favours more probable next tokens. Lower values generally suit tasks that require consistency.
* **Top-k** limits the candidate set to a fixed number of the most probable next tokens.
* **Top-p** limits the candidate set to the smallest set of the most probable next tokens whose combined probability reaches a specified threshold.

Record the model name and, where available, its version, the interface and the settings used in the corresponding data management report (see section 8). Include any settings that affect which sources the model can access. When comparing prompt variants, keep the model settings fixed so you can assess the effect of the wording. For tasks that require consistency, repeat the same prompt on the same inputs and check whether differences in the model settings affect the intended use of the results.

##### 4. Write an effective prompt

A prompt directs the model to perform a task. Write it around four components;

* **Context**. State the purpose, relevant definitions, and intended audience or use. Use the definitions agreed for the assessment where relevant.
* **Instructions**. Ask a specific question or give a direct action. Specify the evidence rules, constraints and exclusions. Describe what the model may change and what it must preserve. Depending on the task, this may include meaning, attribution, uncertainty, values, units, relationships or the behaviour of an existing procedure. Where the source records different interpretations, instruct the model to retain those differences.
* **Source material**. Identify the exact material the model may use. This may be the input itself, a set of references selected by the expert, or both. Give enough detail to identify the relevant version, passage, file or field. State explicitly that the model must use only these sources for substantive content. It must not add facts, references or interpretations from the internet, other connected sources or its general knowledge. If the designated material does not support an answer, ask the model to identify what is missing and leave the point unresolved. Make clear where the instructions end and the source material begins.
* **Expected output**. Specify the format, required elements and how to handle insufficient information. Choose an output that allows an author to check the work. A factual claim may need a precise source location. A revision may need a record of the substantive changes. A procedure may need a result that can be tested independently. Specify where the AI-use disclaimer will appear in the output or its accompanying metadata.

Keep wording concise. Include a representative example when the expected answer is hard to infer from the instructions alone. Split complex work into focused tasks and reuse a template for questions that follow the same structure. Test changes on the same inputs so you can see which revisions improve the result. Contact the Data TSU to access examples of prompts used in previous assessments.

##### 5. Record the AI-use disclaimer in the prompt protocol

In line with the general principle “Transparency and disclosure” outlined in the IPBES Code of practice on the use of AI<sup>\[4]</sup>, the expert who prepares the prompt protocol should draft the AI-use disclaimer and record it in the protocol for future reference. The disclaimer should identify the tool and model, describe the task for which AI was used, and state that the output is pending expert verification. Keep the disclaimer with the output or in the run metadata, where it can be traced to each output it covers. For a batch processed for the same task under one protocol, a single disclaimer in the run metadata is sufficient if it applies to every output. After review, the responsible expert should update the disclaimer to record who checked the output, how it was checked, and whether it was used in the assessment.

##### 6. Validate the protocol, verify the outputs and assess robustness

In line with the general principle “Responsibility and Accountability” outlined in the IPBES Code of practice on the use of AI<sup>\[5]</sup> validation is necessary. Validation establishes whether the prompt protocol is suitable for the assessment task. Verification checks that the outputs used in the assessment are accurate and supported by the source material. Even if a protocol performs well in a pilot, it may still produce an error in an individual output. Plan both verification and validation checks before running the protocol on a large scale.

**Define what counts as success**. Before testing begins, specify how the outputs will be judged. Depending on the task, consider factors such as accuracy, completeness, fidelity to the input, adherence to instructions, and compliance with the required format. Decide which errors are acceptable and which require changes to the protocol.\
Pilot and review the outputs. Test the protocol on typical inputs and difficult cases. Include at least one case in which the permitted sources are insufficient. Ensure that the model identifies the gap. Also, test whether it preserves qualifications, uncertainty, and attribution when the task requires a change in wording or form. If the protocol is to be used across languages, regions or knowledge systems, include relevant material in the pilot and involve experts who can judge whether its meaning has been preserved.

**Verify the outputs used in the assessment**. Match the check to the task assigned to the model. Compare the expert's exact sources with the citations and substantive claims. Ensure that each cited passage supports the stated claim. If the task involves changing how material is expressed or presented, compare the result with the original to check for any omissions, shifts in emphasis or changes in meaning. If the task produces a procedure or calculation, test it using known inputs and check the result independently. Automated checks can confirm whether required fields are present and whether values fall within specified limits. Ultimately, an expert must judge whether the result is scientifically sound and suitable for its intended use.

**Assess robustness**. Repeat the same prompts on the same inputs to see if the outputs vary in a way that affects their use. If the protocol is to be used across different models or platforms, test it in each intended setting. If several models contribute to one task, test the complete workflow, including any steps that pass outputs from one model to another. Review any disagreements against the original inputs and acceptance criteria. Consistency can be indicated by agreement across runs. However, correctness requires checking against the source material or an independently established result.

**Revise, retest and document**. Record the inputs that were tested, the checks that were performed, who performed them, any errors that were found, and any changes that were made to the protocol. Retest the revised version using inputs that were not used to refine it. Once the protocol meets the acceptance criteria, adopt it and document any remaining limitations. If an error is found after the protocol has been applied, identify which outputs may be affected and review them before use.

##### 7. Computational resources and environmental footprint

Use AI where it offers clear benefits. Only supply the material needed for the task and request an output of an appropriate length. Run a pilot on a small scale, reusing validated prompts for comparable tasks after checking they meet the new task’s criteria. Choose the approach that uses the fewest resources and still meets those criteria. Before a large-scale operation, use the pilot to estimate the number of model calls and the volume of input and output required. A token counter or platform usage report can help to identify repeated material and unnecessarily long responses. Check whether a smaller model can achieve the same standard or whether an existing tool can complete a routine step. Verify intermediate results so that a change to one step does not require the entire workflow to be repeated.

AI can help to shorten a prompt or identify repetitive steps that could be handled more efficiently. Test the revised workflow on the same validation sample before applying it on a larger scale. Plan the repeat runs needed to assess robustness and avoid redundant production runs. Use model calls and token counts to track usage. Estimating energy consumption or emissions requires additional information about the model and computing infrastructure. Where an estimate is available, record its source, scope, and assumptions.

##### 8. Assign responsibilities and document the workflow

**Assign responsibilities**. The assessment team identifies the need, selects the permitted sources, provides the necessary definitions for the task, and writes the prompt protocol. If need be, they also designate a focal point to coordinate with the knowledge and data technical support unit to assess the feasibility of the task, develop and test the prompts, agree on the workflow, and review the results. Responsible experts then validate the protocol, verify the outputs and decide how they may be used. Scientific interpretation and assessment judgements remain with the authors.

**Document the workflow**. Disclose each use of AI and its methodology in the Data Management Report. Maintain a record of the purpose, input sources and versions, eligibility rules where relevant, exact prompts and versions, model and platform identifiers, run dates, settings and outputs. Document who checked the outputs, what they corrected or excluded and how any disagreements were resolved. Record any limitations that affect interpretation or use. Apply the same confidentiality safeguards to prompts, outputs and verification records as to the assessment material they contain. Identify the chapter, section, table, figure, analysis or other assessment material that was informed by the workflow. Keep the disclaimer from the prompt with the workflow record. Once verification is complete, update the disclaimer to state what the tool contributed, who checked the result, how it was checked, and whether it was used. The authors remain responsible for the final assessment material.

For questions about this guideline or a proposed use of AI, contact the IPBES Technical Support Unit for Knowledge and Data at [aidin.niamir@senckenberg.de](mailto:aidin.niamir@senckenberg.de)

IPBES Data and Knowledge Management Policy\
[https://doi.org/10.5281/zenodo.3551078](https://www.google.com/url?q=https://doi.org/10.5281/zenodo.3551078\&sa=D\&source=editors\&ust=1796026852119625\&usg=AOvVaw0lIFa_FCcRvI3uRvINsd_U)

IPBES Code of Practice on the Use of Artificial Intelligence\
[https://doi.org/10.5281/zenodo.17628864](https://www.google.com/url?q=https://doi.org/10.5281/zenodo.17628864\&sa=D\&source=editors\&ust=1796026852119754\&usg=AOvVaw0K_tZn1hmMrobhFtC_9M4C)

IPBES Assessment Guide on the Use of AI\
[https://www.ipbes.net/assessment-guide\_use-of-AI](https://www.google.com/url?q=https://www.ipbes.net/assessment-guide_use-of-AI?utm_source%3Dchatgpt.com\&sa=D\&source=editors\&ust=1796026852119855\&usg=AOvVaw2WsF6i1qcbeOX9d8e_p3LJ)

Code of Conduct for IPBES Experts\
[https://files.ipbes.net/ipbes-web-prod-public-files/2023-02/Code\_of\_conduct\_for\_IPBES\_experts.pdf](https://www.google.com/url?q=https://files.ipbes.net/ipbes-web-prod-public-files/2023-02/Code_of_conduct_for_IPBES_experts.pdf?utm_source%3Dchatgpt.com\&sa=D\&source=editors\&ust=1796026852119969\&usg=AOvVaw0D6nlu2RR_lQH4P5wlV3Ku)

***

\[1] [https://doi.org/10.5281/zenodo.3551078](https://doi.org/10.5281/zenodo.3551078)

\[2] [https://doi.org/10.5281/zenodo.17628864](https://doi.org/10.5281/zenodo.17628864)

\[3] [https://files.ipbes.net/ipbes-web-prod-public-files/2023-02/Code\_of\_conduct\_for\_IPBES\_experts.pdf](https://www.google.com/url?q=https://files.ipbes.net/ipbes-web-prod-public-files/2023-02/Code_of_conduct_for_IPBES_experts.pdf\&sa=D\&source=editors\&ust=1796026852120160\&usg=AOvVaw2soA7wmyUkcoDz0F3ddL5J)&#x20;

\[4]  [https://doi.org/10.5281/zenodo.17628864](https://doi.org/10.5281/zenodo.17628864)

\[5]  [https://doi.org/10.5281/zenodo.17628864](https://doi.org/10.5281/zenodo.17628864)
