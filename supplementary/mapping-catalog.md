# UX Smell → PAF Quality Cost Mapping Catalogue

Complete catalogue of **183 mapping entries** (97 Primary, 86 Secondary) linking the 34 UX smells to the PAF quality costs. Each entry records a unique mapping ID (M001–M183), the linked cost, the priority (Primary = directly and almost inevitably triggered; Secondary = plausibly increased depending on context), the causal mechanism, and a reference to the supporting Proof-of-Concept scenario (see `poc-scenarios.md`).

## S01 — Undescriptive Element

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M001 | C01 — Necessary Rework | Primary | Renaming element or changing widget requires redesign and retesting. | P01 |
| M097 | C11 — Design Reviews | Primary | Design-level review needed to clarify element naming and purpose. | P097 |
| M002 | C26 — Usability Testing | Primary | Focused evaluation needed to confirm user confusion with labels. | P02 |
| M003 | C16 — Metrics-Based QA | Secondary | Interaction metrics needed to detect misinterpretation of elements. | P03 |
| M098 | C02 — Declining Market Positioning | Secondary | Reduces perceived quality if unresolved post-release. | P098 |

## S02 — Misleading Link

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M004 | C01 — Necessary Rework | Primary | Correcting link text and destination requires content and code changes. | P04 |
| M005 | C11 — Design Reviews | Primary | Review needed to verify link text accurately reflects target content. | P05 |
| M006 | C26 — Usability Testing | Primary | Testing needed to confirm users reach expected destination via links. | P06 |
| M099 | C02 — Declining Market Positioning | Secondary | Reduces perceived quality if unresolved post-release. | P099 |
| M100 | C04 — Lost Opportunity Cost | Secondary | Users abandon navigation when links lead to unexpected destinations. | P100 |
| M101 | C16 — Metrics-Based QA | Secondary | Click-through and bounce metrics needed to detect misleading links. | P101 |

## S03 — No Processing Page

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M007 | C04 — Lost Opportunity Cost | Primary | Users abandon tasks when no feedback is shown during processing. | P07 |
| M008 | C01 — Necessary Rework | Primary | Adding loading indicators requires UI redesign across async flows. | P08 |
| M009 | C26 — Usability Testing | Primary | Evaluation needed to verify users perceive system responsiveness. | P09 |
| M102 | C02 — Declining Market Positioning | Secondary | Reduces perceived quality if unresolved post-release. | P102 |
| M103 | C06 — Failure Recovery Research | Secondary | Investigation effort for production incidents caused by smell. | P103 |
| M104 | C24 — System Testing | Secondary | End-to-end system testing needed to verify integrated behavior. | P104 |

## S04 — Free Input for Limited Values

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M010 | C01 — Necessary Rework | Primary | Replacing free-text fields with constrained widgets requires refactoring. | P10 |
| M011 | C11 — Design Reviews | Primary | Review needed to identify fields that should use constrained controls. | P11 |
| M012 | C26 — Usability Testing | Primary | Evaluation needed to confirm correct input widget improves task completion. | P12 |
| M105 | C02 — Declining Market Positioning | Secondary | Reduces perceived quality if unresolved post-release. | P105 |
| M106 | C06 — Failure Recovery Research | Secondary | Investigation effort for production incidents caused by smell. | P106 |
| M107 | C12 — Unit Testing | Secondary | Additional edge cases and input paths to cover. | P107 |
| M108 | C15 — Acceptance / Integration Testing | Secondary | End-to-end flow verification effort increases. | P108 |
| M109 | C16 — Metrics-Based QA | Secondary | Error-rate metrics needed to detect invalid free-text submissions. | P109 |

## S05 — Unformatted Input

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M013 | C01 — Necessary Rework | Primary | Adding input masks or formatting logic requires component rework. | P13 |
| M014 | C11 — Design Reviews | Primary | Review needed to determine proper format constraints per field. | P14 |
| M015 | C26 — Usability Testing | Primary | Testing needed to verify formatting aids reduce input errors. | P15 |
| M110 | C02 — Declining Market Positioning | Secondary | Reduces perceived quality if unresolved post-release. | P110 |
| M111 | C06 — Failure Recovery Research | Secondary | Investigation effort for production incidents caused by smell. | P111 |
| M112 | C12 — Unit Testing | Secondary | Additional edge cases and input paths to cover. | P112 |
| M113 | C15 — Acceptance / Integration Testing | Secondary | End-to-end flow verification effort increases. | P113 |

## S06 — Short Input

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M016 | C01 — Necessary Rework | Primary | Resizing input fields and adjusting layout requires UI rework. | P16 |
| M017 | C26 — Usability Testing | Primary | Testing needed to verify adequate field sizing for expected input. | P17 |
| M018 | C16 — Metrics-Based QA | Secondary | Truncation and error metrics needed to detect undersized fields. | P18 |
| M114 | C02 — Declining Market Positioning | Secondary | Reduces perceived quality if unresolved post-release. | P114 |
| M115 | C11 — Design Reviews | Secondary | Review needed to validate field sizes match expected data lengths. | P115 |

## S07 — Unnecessary Bulk Action

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M019 | C01 — Necessary Rework | Primary | Removing or scoping bulk actions requires interaction redesign. | P19 |
| M020 | C11 — Design Reviews | Primary | Review needed to verify bulk actions are justified by use cases. | P20 |
| M021 | C26 — Usability Testing | Primary | Testing needed to confirm bulk actions do not cause accidental changes. | P21 |
| M116 | C04 — Lost Opportunity Cost | Primary | Users avoid features when bulk actions risk unintended side effects. | P116 |
| M117 | C02 — Declining Market Positioning | Secondary | Reduces perceived quality if unresolved post-release. | P117 |
| M118 | C16 — Metrics-Based QA | Secondary | Usage metrics needed to detect misuse of bulk action controls. | P118 |

## S08 — Overlooked Content

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M022 | C01 — Necessary Rework | Primary | Restructuring layout to surface hidden content requires redesign. | P22 |
| M024 | C11 — Design Reviews | Primary | Review needed to ensure important content is visually prominent. | P24 |
| M023 | C16 — Metrics-Based QA | Secondary | Scroll-depth and attention metrics needed to detect overlooked areas. | P23 |
| M119 | C02 — Declining Market Positioning | Secondary | Reduces perceived quality if unresolved post-release. | P119 |
| M120 | C04 — Lost Opportunity Cost | Secondary | Users miss key information when content is buried or hidden. | P120 |
| M121 | C26 — Usability Testing | Secondary | Testing needed to verify users notice and engage with key content. | P121 |

## S09 — Distant Content

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M025 | C04 — Lost Opportunity Cost | Primary | Users abandon tasks when related content is too far apart. | P25 |
| M026 | C01 — Necessary Rework | Primary | Reorganizing layout to group related content requires restructuring. | P26 |
| M027 | C11 — Design Reviews | Primary | Review needed to co-locate contextually related information. | P27 |
| M122 | C02 — Declining Market Positioning | Secondary | Reduces perceived quality if unresolved post-release. | P122 |
| M123 | C16 — Metrics-Based QA | Secondary | Navigation metrics needed to detect excessive scrolling between content. | P123 |
| M124 | C26 — Usability Testing | Secondary | Testing needed to verify content proximity supports task completion. | P124 |

## S10 — No Client Validation

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M028 | C01 — Necessary Rework | Primary | Implementing client-side validation rules requires form component rework. | P28 |
| M029 | C26 — Usability Testing | Primary | Testing needed to verify inline validation prevents user frustration. | P29 |
| M030 | C16 — Metrics-Based QA | Secondary | Submission error metrics needed to detect missing client validation. | P30 |
| M125 | C02 — Declining Market Positioning | Secondary | Reduces perceived quality if unresolved post-release. | P125 |
| M126 | C04 — Lost Opportunity Cost | Secondary | Users abandon forms after repeated server-side rejection cycles. | P126 |
| M127 | C06 — Failure Recovery Research | Secondary | Investigation effort for production incidents caused by smell. | P127 |
| M128 | C12 — Unit Testing | Secondary | Additional edge cases and input paths to cover. | P128 |
| M129 | C15 — Acceptance / Integration Testing | Secondary | End-to-end flow verification effort increases. | P129 |

## S11 — Late Validation

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M031 | C01 — Necessary Rework | Primary | Moving validation to earlier stages requires event-handling refactoring. | P31 |
| M032 | C26 — Usability Testing | Primary | Testing needed to verify earlier feedback reduces user errors. | P32 |
| M033 | C16 — Metrics-Based QA | Secondary | Error timing metrics needed to detect delayed validation feedback. | P33 |
| M130 | C02 — Declining Market Positioning | Secondary | Reduces perceived quality if unresolved post-release. | P130 |
| M131 | C04 — Lost Opportunity Cost | Secondary | Users abandon flows when errors appear too late in the process. | P131 |
| M132 | C06 — Failure Recovery Research | Secondary | Investigation effort for production incidents caused by smell. | P132 |
| M133 | C12 — Unit Testing | Secondary | Additional edge cases and input paths to cover. | P133 |
| M134 | C15 — Acceptance / Integration Testing | Secondary | End-to-end flow verification effort increases. | P134 |

## S12 — Abandoned Form

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M034 | C01 — Necessary Rework | Primary | Redesigning forms to reduce abandonment requires structural changes. | P34 |
| M036 | C26 — Usability Testing | Primary | Testing needed to identify form fields causing user drop-off. | P36 |
| M135 | C04 — Lost Opportunity Cost | Primary | Users abandon incomplete forms, resulting in lost conversions. | P135 |
| M035 | C16 — Metrics-Based QA | Secondary | Abandonment-rate metrics needed per form step and field. | P35 |
| M136 | C02 — Declining Market Positioning | Secondary | Reduces perceived quality if unresolved post-release. | P136 |
| M137 | C03 — Additional Costs for Marketing | Secondary | Extra onboarding or support content needed post-release. | P137 |

## S13 — Scarce Search Results

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M037 | C04 — Lost Opportunity Cost | Primary | Users leave when search returns too few or no useful results. | P37 |
| M038 | C16 — Metrics-Based QA | Primary | Zero-result and low-result query metrics needed for detection. | P38 |
| M039 | C01 — Necessary Rework | Primary | Improving search indexing and query logic requires backend rework. | P39 |
| M138 | C02 — Declining Market Positioning | Secondary | Reduces perceived quality if unresolved post-release. | P138 |
| M139 | C03 — Additional Costs for Marketing | Secondary | Extra onboarding or support content needed post-release. | P139 |
| M140 | C06 — Failure Recovery Research | Secondary | Investigation effort for production incidents caused by smell. | P140 |
| M141 | C26 — Usability Testing | Secondary | Testing needed to evaluate search result relevance and coverage. | P141 |

## S14 — Useless Search Results

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M040 | C16 — Metrics-Based QA | Primary | Result relevance and click-through metrics needed for detection. | P40 |
| M041 | C01 — Necessary Rework | Primary | Improving ranking and filtering algorithms requires search rework. | P41 |
| M042 | C04 — Lost Opportunity Cost | Secondary | Users abandon search when results lack relevance to their query. | P42 |
| M142 | C02 — Declining Market Positioning | Secondary | Reduces perceived quality if unresolved post-release. | P142 |
| M143 | C06 — Failure Recovery Research | Secondary | Investigation effort for production incidents caused by smell. | P143 |
| M144 | C26 — Usability Testing | Secondary | Testing needed to evaluate result quality and user satisfaction. | P144 |

## S15 — Wrong Default Value

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M043 | C16 — Metrics-Based QA | Primary | Override-rate metrics needed to detect poorly chosen defaults. | P43 |
| M044 | C01 — Necessary Rework | Primary | Correcting defaults requires data analysis and component updates. | P44 |
| M045 | C26 — Usability Testing | Secondary | Testing needed to verify defaults match common user expectations. | P45 |
| M145 | C02 — Declining Market Positioning | Secondary | Reduces perceived quality if unresolved post-release. | P145 |
| M146 | C04 — Lost Opportunity Cost | Secondary | Users make errors or abandon tasks due to incorrect defaults. | P146 |
| M147 | C11 — Design Reviews | Secondary | Review needed to validate default values against user research data. | P147 |

## S16 — Unresponsive Element

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M046 | C01 — Necessary Rework | Primary | Adding responsive behavior to static elements requires code changes. | P46 |
| M047 | C11 — Design Reviews | Primary | Review needed to identify elements lacking proper interactive feedback. | P47 |
| M048 | C26 — Usability Testing | Primary | Testing needed to verify elements respond to user interaction promptly. | P48 |
| M148 | C02 — Declining Market Positioning | Secondary | Reduces perceived quality if unresolved post-release. | P148 |
| M149 | C04 — Lost Opportunity Cost | Secondary | Users abandon interactions when elements appear non-functional. | P149 |
| M150 | C06 — Failure Recovery Research | Secondary | Investigation effort for production incidents caused by smell. | P150 |
| M151 | C17 — Regression Testing | Secondary | Regression testing needed to verify fix introduces no new issues. | P151 |

## S17 — Large Component

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M049 | C01 — Necessary Rework | Primary | Splitting oversized component into smaller units requires refactoring. | P49 |
| M050 | C11 — Design Reviews | Primary | Review needed to identify decomposition boundaries in large components. | P50 |
| M051 | C16 — Metrics-Based QA | Primary | Complexity and size metrics needed to detect oversized components. | P51 |
| M152 | C10 — Code Inspection | Secondary | Increases code review effort due to smell complexity. | P152 |
| M153 | C17 — Regression Testing | Secondary | Regression testing needed to verify fix introduces no new issues. | P153 |
| M154 | C25 — Test Automation | Secondary | Increases effort to set up and maintain automated tests. | P154 |

## S18 — Too Many Props

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M052 | C11 — Design Reviews | Primary | Review needed to consolidate or restructure excessive prop interfaces. | P52 |
| M053 | C01 — Necessary Rework | Primary | Reducing props by grouping or extracting sub-components requires rework. | P53 |
| M054 | C16 — Metrics-Based QA | Primary | Prop-count metrics needed to detect overloaded component interfaces. | P54 |
| M155 | C10 — Code Inspection | Secondary | Increases code review effort due to smell complexity. | P155 |
| M156 | C17 — Regression Testing | Secondary | Regression testing needed to verify fix introduces no new issues. | P156 |

## S19 — Inheritance Instead of Composition

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M055 | C11 — Design Reviews | Primary | Review needed to replace inheritance hierarchies with composition. | P55 |
| M056 | C01 — Necessary Rework | Primary | Refactoring from inheritance to composition requires structural changes. | P56 |
| M057 | C17 — Regression Testing | Primary | Regression testing needed to verify fix introduces no new issues. | P57 |
| M157 | C20 — Process Quality Appraisal | Secondary | Process review needed to prevent recurrence. | P157 |

## S20 — Props in Initial State

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M058 | C01 — Necessary Rework | Primary | Decoupling initial state from props requires reactivity refactoring. | P58 |
| M059 | C11 — Design Reviews | Primary | Review needed to identify state initialization coupled to props. | P59 |
| M060 | C17 — Regression Testing | Primary | Regression testing needed to verify fix introduces no new issues. | P60 |
| M158 | C12 — Unit Testing | Secondary | Additional edge cases and input paths to cover. | P158 |
| M159 | C20 — Process Quality Appraisal | Secondary | Process review needed to prevent recurrence. | P159 |

## S21 — Direct DOM Manipulation

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M061 | C11 — Design Reviews | Primary | Review needed to replace direct DOM calls with framework reactivity. | P61 |
| M062 | C01 — Necessary Rework | Primary | Replacing DOM manipulation with reactive bindings requires refactoring. | P62 |
| M063 | C17 — Regression Testing | Primary | Regression testing needed to verify fix introduces no new issues. | P63 |
| M160 | C12 — Unit Testing | Secondary | Additional edge cases and input paths to cover. | P160 |
| M161 | C24 — System Testing | Secondary | End-to-end system testing needed to verify integrated behavior. | P161 |

## S22 — Force Update

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M064 | C11 — Design Reviews | Primary | Review needed to identify root cause behind force update usage. | P64 |
| M065 | C01 — Necessary Rework | Primary | Removing force update by fixing reactivity requires state refactoring. | P65 |
| M066 | C17 — Regression Testing | Primary | Regression testing needed to verify fix introduces no new issues. | P66 |
| M162 | C24 — System Testing | Secondary | End-to-end system testing needed to verify integrated behavior. | P162 |

## S23 — JSX Outside Render Method

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M067 | C11 — Design Reviews | Primary | Review needed to relocate JSX into proper render boundaries. | P67 |
| M068 | C01 — Necessary Rework | Primary | Moving JSX into render methods requires component restructuring. | P68 |
| M069 | C16 — Metrics-Based QA | Primary | Structural metrics needed to detect JSX placement violations. | P69 |
| M163 | C10 — Code Inspection | Secondary | Increases code review effort due to smell complexity. | P163 |
| M164 | C17 — Regression Testing | Secondary | Regression testing needed to verify fix introduces no new issues. | P164 |

## S24 — Uncontrolled Components

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M070 | C11 — Design Reviews | Primary | Review needed to convert uncontrolled inputs to controlled bindings. | P70 |
| M071 | C01 — Necessary Rework | Primary | Converting to controlled components requires state management changes. | P71 |
| M072 | C17 — Regression Testing | Primary | Regression testing needed to verify fix introduces no new issues. | P72 |
| M165 | C12 — Unit Testing | Secondary | Additional edge cases and input paths to cover. | P165 |
| M166 | C15 — Acceptance / Integration Testing | Secondary | End-to-end flow verification effort increases. | P166 |

## S25 — Large File

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M073 | C11 — Design Reviews | Primary | Review needed to identify modularization boundaries in large files. | P73 |
| M074 | C01 — Necessary Rework | Primary | Splitting large files into cohesive modules requires restructuring. | P74 |
| M075 | C16 — Metrics-Based QA | Primary | File-size and complexity metrics needed to detect oversized files. | P75 |
| M167 | C10 — Code Inspection | Secondary | Increases code review effort due to smell complexity. | P167 |
| M168 | C18 — Documentation | Secondary | Documentation updates required to reflect structural changes. | P168 |
| M169 | C17 — Regression Testing | Secondary | Regression testing needed to verify fix introduces no new issues. | P169 |

## S26 — Prop Drilling

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M076 | C11 — Design Reviews | Primary | Review needed to replace prop chains with provide/inject or stores. | P76 |
| M077 | C01 — Necessary Rework | Primary | Refactoring deep prop chains to state management requires rework. | P77 |
| M078 | C17 — Regression Testing | Primary | Regression testing needed to verify fix introduces no new issues. | P78 |
| M170 | C20 — Process Quality Appraisal | Secondary | Process review needed to prevent recurrence. | P170 |

## S27 — Duplicated Component

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M079 | C11 — Design Reviews | Primary | Review needed to identify and consolidate duplicated components. | P79 |
| M080 | C01 — Necessary Rework | Primary | Merging duplicated components into shared abstractions requires rework. | P80 |
| M081 | C17 — Regression Testing | Primary | Regression testing needed to verify fix introduces no new issues. | P81 |
| M171 | C10 — Code Inspection | Secondary | Increases code review effort due to smell complexity. | P171 |
| M172 | C20 — Process Quality Appraisal | Secondary | Process review needed to prevent recurrence. | P172 |

## S28 — Low Cohesion

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M082 | C11 — Design Reviews | Primary | Review needed to separate unrelated responsibilities into distinct units. | P82 |
| M083 | C01 — Necessary Rework | Primary | Extracting unrelated logic into separate components requires refactoring. | P83 |
| M084 | C17 — Regression Testing | Primary | Regression testing needed to verify fix introduces no new issues. | P84 |
| M173 | C20 — Process Quality Appraisal | Secondary | Process review needed to prevent recurrence. | P173 |

## S29 — Any Type

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M085 | C01 — Necessary Rework | Primary | Replacing `any` with specific types requires type-system rework. | P85 |
| M086 | C11 — Design Reviews | Primary | Review needed to define proper types for all `any`-typed values. | P86 |
| M087 | C17 — Regression Testing | Primary | Regression testing needed to verify fix introduces no new issues. | P87 |

## S30 — Non-Null Assertions

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M088 | C01 — Necessary Rework | Primary | Replacing non-null assertions with proper null checks requires rework. | P88 |
| M089 | C11 — Design Reviews | Primary | Review needed to add safe null-handling for asserted references. | P89 |
| M090 | C17 — Regression Testing | Primary | Regression testing needed to verify fix introduces no new issues. | P90 |

## S31 — Enum Implicit Values

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M091 | C01 — Necessary Rework | Primary | Adding explicit values to enums requires updates across usages. | P91 |
| M092 | C11 — Design Reviews | Primary | Review needed to assign meaningful explicit values to enum members. | P92 |
| M093 | C17 — Regression Testing | Primary | Regression testing needed to verify fix introduces no new issues. | P93 |

## S32 — Missing Union Type Abstraction

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M094 | C01 — Necessary Rework | Primary | Extracting repeated union types into named aliases requires refactoring. | P94 |
| M095 | C11 — Design Reviews | Primary | Review needed to identify and consolidate duplicated union type patterns. | P95 |
| M096 | C16 — Metrics-Based QA | Primary | Duplication metrics needed to detect repeated inline union types. | P96 |

## S33 — Multiple Booleans for State

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M174 | C01 — Necessary Rework | Primary | Replacing boolean flags with a state enum requires logic refactoring. | P174 |
| M175 | C11 — Design Reviews | Primary | Review needed to model state transitions as a single discriminant. | P175 |
| M176 | C17 — Regression Testing | Primary | Regression testing needed to verify fix introduces no new issues. | P176 |
| M177 | C12 — Unit Testing | Secondary | Additional edge cases and input paths to cover. | P177 |
| M178 | C16 — Metrics-Based QA | Secondary | State conflict metrics needed to detect invalid boolean combinations. | P178 |

## S34 — Overly Flexible Props

| ID | Cost | Priority | Causation | PoC |
|----|------|----------|-----------|-----|
| M179 | C01 — Necessary Rework | Primary | Constraining overly broad prop types requires interface tightening. | P179 |
| M180 | C11 — Design Reviews | Primary | Review needed to restrict prop types to actually expected values. | P180 |
| M181 | C17 — Regression Testing | Primary | Regression testing needed to verify fix introduces no new issues. | P181 |
| M182 | C10 — Code Inspection | Secondary | Increases code review effort due to smell complexity. | P182 |
| M183 | C12 — Unit Testing | Secondary | Additional edge cases and input paths to cover. | P183 |

