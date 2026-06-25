# Proof-of-Concept Scenarios

Complete set of **183 Proof-of-Concept (PoC) scenarios** that support the smell-to-cost mappings (see `mapping-catalog.md`). Each PoC consists of a **Scenario** — a concrete, plausible situation in which the smell manifests — and an **Expected Outcome** — the quality cost that results from it. Scenarios are grouped by smell, following the current smell taxonomy.

## S01 — Undescriptive Element

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P01 | C01 — Necessary Rework | Users repeatedly hover over the displayed account name expecting to find "Log out". | The team renames the element or changes the account widget, then updates and retests the flow. |
| P097 | C11 — Design Reviews | The team identifies unclear icons or labels in the navigation that users hover over expecting tooltips and schedules a design review to evaluate the current approach and plan a better alternative. | A design review is conducted to evaluate the current approach and plan a better alternative. |
| P02 | C26 — Usability Testing | Several users pause and hover over the same icon or label looking for clarification. | The team performs focused usability evaluation to verify confusion and compare clearer alternatives. |
| P03 | C16 — Metrics-Based QA | The team tracks tooltip-attempt frequency for one element before and after redesign. | Extra metric collection, analysis, and reporting effort is incurred to assess improvement. |
| P098 | C02 — Declining Market Positioning | After release, users encounter unclear icons or labels in the navigation that users hover over expecting tooltips. Negative reviews mention confusing UX, and competitors with cleaner interfaces gain preference. | Users may perceive the product as lower quality, leading to declining adoption or competitive disadvantage. |

## S02 — Misleading Link

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P04 | C01 — Necessary Rework | Users repeatedly click a vague "Learn more" link on a product page and return immediately because it opens irrelevant generic content. | The team rewrites the link text, adjusts the destination wording or placement, and retests the navigation path. |
| P05 | C11 — Design Reviews | Production data shows frequent quick-return navigation from the same anchor. | Designers and developers review the anchor text and surrounding navigation labels to improve information scent. |
| P06 | C26 — Usability Testing | In testing, multiple users click a link expecting one type of content and quickly go back when the destination is not what they expected. | The team runs focused usability sessions to validate clearer link names and check whether backtracking decreases. |
| P099 | C02 — Declining Market Positioning | After release, users encounter a vague "Learn more" link leading to irrelevant generic content. Negative reviews mention confusing UX, and competitors with cleaner interfaces gain preference. | Users may perceive the product as lower quality, leading to declining adoption or competitive disadvantage. |
| P100 | C04 — Lost Opportunity Cost | During live use, users follow links to unexpected destinations and immediately return. Some users give up or switch to a competitor, causing missed conversions. | Some users abandon the task or delay completion, resulting in missed conversions or opportunity loss. |
| P101 | C16 — Metrics-Based QA | The team instruments metrics to detect and monitor the occurrence of a vague "Learn more" link leading to irrelevant generic content, adding collection and analysis effort. | Extra metric collection and analysis effort is incurred to detect and monitor the issue. |

## S03 — No Processing Page

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P07 | C04 — Lost Opportunity Cost | During checkout, users wait more than 10 seconds after clicking "Pay" and see no progress indicator. | Some users abandon the flow before completion, causing lost conversions or delayed task completion. |
| P08 | C01 — Necessary Rework | A booking page often stalls after form submission with no visual feedback. | The team adds a processing page or progress indicator, updates the flow, and retests the interaction. |
| P09 | C26 — Usability Testing | After adding a loading indicator, the team runs focused sessions to see whether users now understand that the request is still in progress. | Extra usability evaluation effort is incurred to validate that the redesign reduces confusion and abandonment. |
| P102 | C02 — Declining Market Positioning | After release, users encounter a checkout page stalling for 10+ seconds after clicking "Pay" with no progress indicator. Negative reviews mention confusing UX, and competitors with cleaner interfaces gain preference. | Users may perceive the product as lower quality, leading to declining adoption or competitive disadvantage. |
| P103 | C06 — Failure Recovery Research | Production reports show repeated issues related to a checkout page stalling for 10+ seconds after clicking "Pay" with no progress indicator. The team spends time investigating root causes and evaluating recovery options. | The team invests investigation and diagnosis effort before a fix strategy is defined. |
| P104 | C24 — System Testing | After fixing a checkout page stalling for 10+ seconds after clicking "Pay" with no progress indicator, the team performs end-to-end system testing to verify that the integrated application works correctly. | End-to-end system testing effort is incurred to verify correctness in the full application context. |

## S04 — Free Input for Limited Values

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P10 | C01 — Necessary Rework | A checkout form asks users to type the city manually, even though the business only serves a limited set of cities and most users enter the same few values. | The team replaces the field with autocomplete or a select widget, updates validation rules, and retests the flow. |
| P11 | C11 — Design Reviews | A registration form uses free text for "Country," and analytics show that most submissions fall into a small repeated set of values. | Designers and developers review the form and choose a more suitable input control for the field. |
| P12 | C26 — Usability Testing | The team compares the current free-text city field with an autocomplete version in focused user evaluation. | Additional usability-testing effort is incurred to check whether typing effort, confidence, and completion improve. |
| P105 | C02 — Declining Market Positioning | After release, users encounter a free-text city field in a checkout form that only serves a limited set of cities. Negative reviews mention confusing UX, and competitors with cleaner interfaces gain preference. | Users may perceive the product as lower quality, leading to declining adoption or competitive disadvantage. |
| P106 | C06 — Failure Recovery Research | Production reports show repeated issues related to a free-text city field in a checkout form that only serves a limited set of cities. The team spends time investigating root causes and evaluating recovery options. | The team invests investigation and diagnosis effort before a fix strategy is defined. |
| P107 | C12 — Unit Testing | When writing unit tests for the affected component, the team must cover additional edge cases introduced by a free-text city field in a checkout form that only serves a limited set of cities. | Additional unit testing effort is incurred to cover edge cases introduced by the smell. |
| P108 | C15 — Acceptance / Integration Testing | During acceptance testing, the team must verify that the flow involving a free-text city field in a checkout form that only serves a limited set of cities works correctly across different scenarios. | Additional acceptance and integration testing effort is incurred to validate the affected user flow. |
| P109 | C16 — Metrics-Based QA | The team instruments metrics to detect and monitor the occurrence of a free-text city field in a checkout form that only serves a limited set of cities, adding collection and analysis effort. | Extra metric collection and analysis effort is incurred to detect and monitor the issue. |

## S05 — Unformatted Input

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P13 | C01 — Necessary Rework | A checkout form asks users to type a date manually in a plain text box, and logged inputs show repeated date-format patterns and correction effort. | The team replaces the field with a calendar/date widget or adds automatic formatting, then updates and retests the form flow. |
| P14 | C11 — Design Reviews | A registration form uses plain text for phone number entry across users from different countries. | Designers and developers review the field and decide whether formatting assistance or a different widget is needed. |
| P15 | C26 — Usability Testing | The team compares the current plain-text date field with a calendar-widget version in focused user evaluation. | Additional usability-testing effort is incurred to verify whether accuracy, speed, and satisfaction improve. |
| P110 | C02 — Declining Market Positioning | After release, users encounter a plain text field for date entry instead of a calendar widget. Negative reviews mention confusing UX, and competitors with cleaner interfaces gain preference. | Users may perceive the product as lower quality, leading to declining adoption or competitive disadvantage. |
| P111 | C06 — Failure Recovery Research | Production reports show repeated issues related to a plain text field for date entry instead of a calendar widget. The team spends time investigating root causes and evaluating recovery options. | The team invests investigation and diagnosis effort before a fix strategy is defined. |
| P112 | C12 — Unit Testing | When writing unit tests for the affected component, the team must cover additional edge cases introduced by a plain text field for date entry instead of a calendar widget. | Additional unit testing effort is incurred to cover edge cases introduced by the smell. |
| P113 | C15 — Acceptance / Integration Testing | During acceptance testing, the team must verify that the flow involving a plain text field for date entry instead of a calendar widget works correctly across different scenarios. | Additional acceptance and integration testing effort is incurred to validate the affected user flow. |

## S06 — Short Input

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P16 | C01 — Necessary Rework | A checkout form uses a very short "Street Address" field, and many users enter values longer than the visible width. | The team widens the field or redesigns the form layout, then updates and retests the flow. |
| P17 | C26 — Usability Testing | In user evaluation, participants struggle to review and correct long values because the field hides much of the entered text. | Additional usability-testing effort is incurred to validate whether a resized field improves readability and correction. |
| P18 | C16 — Metrics-Based QA | In user evaluation, participants struggle to review and correct long values because the field hides much of the entered text. | Extra metric collection and analysis effort is incurred to assess whether the redesign reduced the problem. |
| P114 | C02 — Declining Market Positioning | After release, users encounter a street address field that hides most of the entered text. Negative reviews mention confusing UX, and competitors with cleaner interfaces gain preference. | Users may perceive the product as lower quality, leading to declining adoption or competitive disadvantage. |
| P115 | C11 — Design Reviews | The team identifies a street address field that hides most of the entered text and schedules a design review to evaluate the current approach and plan a better alternative. | A design review is conducted to evaluate the current approach and plan a better alternative. |

## S07 — Unnecessary Bulk Action

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P19 | C01 — Necessary Rework | In a mailbox UI, users usually delete one message at a time, but must first tick a checkbox, then open a bulk-action control, then confirm the action. | The team redesigns the list so single-item actions are directly available, then updates and retests the interaction. |
| P20 | C11 — Design Reviews | Usage data shows that most "bulk" delete operations involve only one selected item. | Designers and developers review the list interaction and adopt a clearer single-item action pattern such as contextual actions. |
| P21 | C26 — Usability Testing | The team compares the original bulk-action flow with a redesigned contextual-action version, including keyboard or screen-reader use. | Additional usability-testing effort is incurred to check whether task time and effort decrease, especially for accessibility-sensitive users. |
| P116 | C04 — Lost Opportunity Cost | During live use, users must go through a multi-step selection process to act on a single item. Some users give up or switch to a competitor, causing missed conversions. | Some users abandon the task or delay completion, resulting in missed conversions or opportunity loss. |
| P117 | C02 — Declining Market Positioning | After release, users encounter a mailbox requiring checkbox selection and bulk-action menu to delete one message. Negative reviews mention confusing UX, and competitors with cleaner interfaces gain preference. | Users may perceive the product as lower quality, leading to declining adoption or competitive disadvantage. |
| P118 | C16 — Metrics-Based QA | The team instruments metrics to detect and monitor the occurrence of a mailbox requiring checkbox selection and bulk-action menu to delete one message, adding collection and analysis effort. | Extra metric collection and analysis effort is incurred to detect and monitor the issue. |

## S08 — Overlooked Content

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P22 | C01 — Necessary Rework | On a long landing page, most users rapidly scroll past the introductory sections and stop near the pricing block. | The team removes or shortens upper-page content, reorganizes the page, and retests the new layout. |
| P24 | C11 — Design Reviews | Behavioral data shows that users consistently skip the upper half of a content-heavy page. | Designers and developers review the page hierarchy and decide whether to split the page or remove redundant content. |
| P23 | C16 — Metrics-Based QA | The team tracks flash-scroll frequency and the repeated landing y-area before and after a page redesign. | Additional metrics collection and analysis effort is incurred to determine whether the content distribution improved. |
| P119 | C02 — Declining Market Positioning | After release, users encounter a product page where users consistently fast-scroll past introductory text to reach pricing. Negative reviews mention confusing UX, and competitors with cleaner interfaces gain preference. | Users may perceive the product as lower quality, leading to declining adoption or competitive disadvantage. |
| P120 | C04 — Lost Opportunity Cost | During live use, users skip upper-page content to reach more relevant information below. Some users give up or switch to a competitor, causing missed conversions. | Some users abandon the task or delay completion, resulting in missed conversions or opportunity loss. |
| P121 | C26 — Usability Testing | The team runs focused usability sessions to confirm that users skip upper-page content to reach more relevant information below and to compare the current design with improved alternatives. | Focused usability evaluation effort is incurred to confirm the issue and validate improvements. |

## S09 — Distant Content

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P25 | C04 — Lost Opportunity Cost | Users looking for shipping information must go through Home → Help → Policies → Delivery before reaching the actual answer, spending only a few seconds on each intermediate page. | Some users abandon the search or delay completing their purchase, leading to lost opportunities. |
| P26 | C01 — Necessary Rework | Analytics show that many users rapidly follow the same multi-step path to reach one destination page. | The team adds a direct link or shortcut, updates the navigation, and retests the flow. |
| P27 | C11 — Design Reviews | Repeated Navigation Path evidence shows that an important destination is buried too deeply in the site structure. | Designers and developers review the information architecture and decide where a shortcut link should be added. |
| P122 | C02 — Declining Market Positioning | After release, users encounter a support article requiring four clicks through a category hierarchy to reach. Negative reviews mention confusing UX, and competitors with cleaner interfaces gain preference. | Users may perceive the product as lower quality, leading to declining adoption or competitive disadvantage. |
| P123 | C16 — Metrics-Based QA | The team instruments metrics to detect and monitor the occurrence of a support article requiring four clicks through a category hierarchy to reach, adding collection and analysis effort. | Extra metric collection and analysis effort is incurred to detect and monitor the issue. |
| P124 | C26 — Usability Testing | The team runs focused usability sessions to confirm that users pass through multiple intermediate pages to reach their actual destination and to compare the current design with improved alternatives. | Focused usability evaluation effort is incurred to confirm the issue and validate improvements. |

## S10 — No Client Validation

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P28 | C01 — Necessary Rework | A checkout form sends all validation to the server, so users only see missing-field errors after submitting and receiving the same form back. | The team adds earlier validation feedback, updates the form behavior, and retests the submission flow. |
| P29 | C26 — Usability Testing | The team compares the original server-side-only form with a redesigned version that shows validation feedback earlier. | Additional usability-testing effort is incurred to verify whether failed submissions decrease and correction becomes easier. |
| P30 | C16 — Metrics-Based QA | The team tracks form rejection rate before and after introducing earlier validation. | Extra metric collection and analysis effort is incurred to assess whether the redesign reduced repeated failed submissions. |
| P125 | C02 — Declining Market Positioning | After release, users encounter a registration form that validates email format only on the server, returning errors after submit. Negative reviews mention confusing UX, and competitors with cleaner interfaces gain preference. | Users may perceive the product as lower quality, leading to declining adoption or competitive disadvantage. |
| P126 | C04 — Lost Opportunity Cost | During live use, users discover errors only after form submission and page reload. Some users give up or switch to a competitor, causing missed conversions. | Some users abandon the task or delay completion, resulting in missed conversions or opportunity loss. |
| P127 | C06 — Failure Recovery Research | Production reports show repeated issues related to a registration form that validates email format only on the server, returning errors after submit. The team spends time investigating root causes and evaluating recovery options. | The team invests investigation and diagnosis effort before a fix strategy is defined. |
| P128 | C12 — Unit Testing | When writing unit tests for the affected component, the team must cover additional edge cases introduced by a registration form that validates email format only on the server, returning errors after submit. | Additional unit testing effort is incurred to cover edge cases introduced by the smell. |
| P129 | C15 — Acceptance / Integration Testing | During acceptance testing, the team must verify that the flow involving a registration form that validates email format only on the server, returning errors after submit works correctly across different scenarios. | Additional acceptance and integration testing effort is incurred to validate the affected user flow. |

## S11 — Late Validation

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P31 | C01 — Necessary Rework | A registration form only shows that required fields are missing after the user clicks Submit, even though submission never proceeds. | The team adds inline or earlier validation, updates the form behavior, and retests the submission flow. |
| P32 | C26 — Usability Testing | The team compares the original post-submit validation form with a redesigned version that provides inline validation while users fill in the fields. | Additional usability-testing effort is incurred to verify whether completion becomes faster and failed attempts decrease. |
| P33 | C16 — Metrics-Based QA | The team tracks failed-submit rate and completion time before and after introducing inline validation. | Extra metric collection and analysis effort is incurred to assess whether the redesign improved success rate and reduced friction. |
| P130 | C02 — Declining Market Positioning | After release, users encounter a checkout form that checks all fields only after clicking Submit, not inline. Negative reviews mention confusing UX, and competitors with cleaner interfaces gain preference. | Users may perceive the product as lower quality, leading to declining adoption or competitive disadvantage. |
| P131 | C04 — Lost Opportunity Cost | During live use, users fill the entire form before discovering validation errors on submit. Some users give up or switch to a competitor, causing missed conversions. | Some users abandon the task or delay completion, resulting in missed conversions or opportunity loss. |
| P132 | C06 — Failure Recovery Research | Production reports show repeated issues related to a checkout form that checks all fields only after clicking Submit, not inline. The team spends time investigating root causes and evaluating recovery options. | The team invests investigation and diagnosis effort before a fix strategy is defined. |
| P133 | C12 — Unit Testing | When writing unit tests for the affected component, the team must cover additional edge cases introduced by a checkout form that checks all fields only after clicking Submit, not inline. | Additional unit testing effort is incurred to cover edge cases introduced by the smell. |
| P134 | C15 — Acceptance / Integration Testing | During acceptance testing, the team must verify that the flow involving a checkout form that checks all fields only after clicking Submit, not inline works correctly across different scenarios. | Additional acceptance and integration testing effort is incurred to validate the affected user flow. |

## S12 — Abandoned Form

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P34 | C01 — Necessary Rework | A registration form asks for many nonessential details up front, and analytics show that a large share of users leave before submitting. | The team splits the form into smaller steps or postpones optional questions, then updates and retests the flow. |
| P36 | C26 — Usability Testing | The team compares the original long form with a redesigned multi-step version in focused user evaluation. | Additional usability-testing effort is incurred to verify whether completion becomes easier and abandonment decreases. |
| P135 | C04 — Lost Opportunity Cost | During live use, users abandon the form before completion due to complexity. Some users give up or switch to a competitor, causing missed conversions. | Some users abandon the task or delay completion, resulting in missed conversions or opportunity loss. |
| P35 | C16 — Metrics-Based QA | The team tracks drop-off rate before and after reducing the number of required fields in the first step of a form. | Extra metric collection and analysis effort is incurred to determine whether abandonment decreased. |
| P136 | C02 — Declining Market Positioning | After release, users encounter a lengthy registration form with 20+ fields that users drop off halfway through. Negative reviews mention confusing UX, and competitors with cleaner interfaces gain preference. | Users may perceive the product as lower quality, leading to declining adoption or competitive disadvantage. |
| P137 | C03 — Additional Costs for Marketing | After release, user complaints about a lengthy registration form with 20+ fields that users drop off halfway through require the team to produce extra help articles, onboarding videos, or in-app guidance. | Extra marketing, onboarding, or support content is produced to compensate for the UX problem. |

## S13 — Scarce Search Results

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P37 | C04 — Lost Opportunity Cost | In an e-commerce site, users search for common product terms, but the search form returns no results for many of them. | Some users abandon the search and leave without purchasing, creating lost opportunities. |
| P38 | C16 — Metrics-Based QA | The team tracks the no-results rate and the ranking of unsuccessful queries before and after adding autocomplete suggestions. | Extra metric collection and analysis effort is incurred to assess whether search effectiveness improved. |
| P39 | C01 — Necessary Rework | Search logs show that many users repeatedly submit queries that return no results, despite being valid product or content intents. | The team adds autocomplete and revises search behavior or indexing rules, then updates and retests the search flow. |
| P138 | C02 — Declining Market Positioning | After release, users encounter a product search returning "No results found" for common queries. Negative reviews mention confusing UX, and competitors with cleaner interfaces gain preference. | Users may perceive the product as lower quality, leading to declining adoption or competitive disadvantage. |
| P139 | C03 — Additional Costs for Marketing | After release, user complaints about a product search returning "No results found" for common queries require the team to produce extra help articles, onboarding videos, or in-app guidance. | Extra marketing, onboarding, or support content is produced to compensate for the UX problem. |
| P140 | C06 — Failure Recovery Research | Production reports show repeated issues related to a product search returning "No results found" for common queries. The team spends time investigating root causes and evaluating recovery options. | The team invests investigation and diagnosis effort before a fix strategy is defined. |
| P141 | C26 — Usability Testing | The team runs focused usability sessions to confirm that users cannot find what they are looking for and may abandon discovery and to compare the current design with improved alternatives. | Focused usability evaluation effort is incurred to confirm the issue and validate improvements. |

## S14 — Useless Search Results

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P40 | C16 — Metrics-Based QA | The team tracks how often search queries return results but users do not click any result item. | Extra metric collection and analysis effort is incurred to determine whether the returned results are actually useful. |
| P41 | C01 — Necessary Rework | A site search returns many product results, but users rarely click them because they do not match the query intent closely enough. | The team revises result relevance or autocomplete behavior, updates the search experience, and retests it. |
| P42 | C04 — Lost Opportunity Cost | Users search for a product category, receive results, but do not click any item and leave the site shortly after. | Some discovery or purchase opportunities are lost because the returned results did not move users toward the desired destination. |
| P142 | C02 — Declining Market Positioning | After release, users encounter a search returning loosely related articles that users browse but never click. Negative reviews mention confusing UX, and competitors with cleaner interfaces gain preference. | Users may perceive the product as lower quality, leading to declining adoption or competitive disadvantage. |
| P143 | C06 — Failure Recovery Research | Production reports show repeated issues related to a search returning loosely related articles that users browse but never click. The team spends time investigating root causes and evaluating recovery options. | The team invests investigation and diagnosis effort before a fix strategy is defined. |
| P144 | C26 — Usability Testing | The team runs focused usability sessions to confirm that search returns results that do not match user intent, leaving them stuck and to compare the current design with improved alternatives. | Focused usability evaluation effort is incurred to confirm the issue and validate improvements. |

## S15 — Wrong Default Value

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P43 | C16 — Metrics-Based QA | The team tracks how often users change the preselected shipping method in a checkout form. | Extra metric collection and analysis effort is incurred to determine whether the default choice matches actual user behavior. |
| P44 | C01 — Necessary Rework | In a registration form, the default country is preset to one option, but most users immediately switch it to another. | The team changes the default value, updates the form configuration, and retests the flow. |
| P45 | C26 — Usability Testing | The team compares the original form with a version using a smarter default for a frequently changed select field. | Additional usability-testing effort is incurred to verify whether completion becomes faster and requires fewer corrections. |
| P145 | C02 — Declining Market Positioning | After release, users encounter a country selector defaulting to "Afghanistan" alphabetically instead of the most common country. Negative reviews mention confusing UX, and competitors with cleaner interfaces gain preference. | Users may perceive the product as lower quality, leading to declining adoption or competitive disadvantage. |
| P146 | C04 — Lost Opportunity Cost | During live use, users must change the default option on nearly every interaction. Some users give up or switch to a competitor, causing missed conversions. | Some users abandon the task or delay completion, resulting in missed conversions or opportunity loss. |
| P147 | C11 — Design Reviews | The team identifies a country selector defaulting to "Afghanistan" alphabetically instead of the most common country and schedules a design review to evaluate the current approach and plan a better alternative. | A design review is conducted to evaluate the current approach and plan a better alternative. |

## S16 — Unresponsive Element

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P46 | C01 — Necessary Rework | In a product list, users repeatedly click the product photo expecting to open the product details page, but nothing happens. | The team turns the photo into a link or changes the widget behavior, then updates and retests the interaction. |
| P47 | C11 — Design Reviews | Analytics show frequent click attempts on underlined text that is actually static. | Designers and developers review the element's affordance and decide whether to make it interactive or restyle it to remove the false cue. |
| P48 | C26 — Usability Testing | The team compares the original interface with a revised version where the misleading element is either clickable or visually neutral. | Additional usability-testing effort is incurred to verify whether mistaken clicks decrease and navigation clarity improves. |
| P148 | C02 — Declining Market Positioning | After release, users encounter a product photo that looks like a link but does not open an enlarged view. Negative reviews mention confusing UX, and competitors with cleaner interfaces gain preference. | Users may perceive the product as lower quality, leading to declining adoption or competitive disadvantage. |
| P149 | C04 — Lost Opportunity Cost | During live use, users repeatedly click an element that does not react. Some users give up or switch to a competitor, causing missed conversions. | Some users abandon the task or delay completion, resulting in missed conversions or opportunity loss. |
| P150 | C06 — Failure Recovery Research | Production reports show repeated issues related to a product photo that looks like a link but does not open an enlarged view. The team spends time investigating root causes and evaluating recovery options. | The team invests investigation and diagnosis effort before a fix strategy is defined. |
| P151 | C17 — Regression Testing | After fixing a product photo that looks like a link but does not open an enlarged view, the team runs regression tests to ensure the change did not break other parts of the application. | Regression testing effort is incurred to verify that the fix did not introduce new issues. |

## S17 — Large Component

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P49 | C01 — Necessary Rework | A checkout component has grown into a single large file with many props, several responsibilities, and many UI states. | The team splits it into smaller components, updates the structure, and retests the affected flows. |
| P50 | C11 — Design Reviews | During a front-end review, a React component is found to be handling too many UI responsibilities at once. | Designers/developers review the component boundaries and decide how to decompose it into smaller, more cohesive parts. |
| P51 | C16 — Metrics-Based QA | The team tracks LOC, number of props, and number of methods for React components and flags outliers over the threshold. | Extra metric collection and analysis effort is incurred to identify oversized components and verify improvement after refactoring. |
| P152 | C10 — Code Inspection | During a code review session, the reviewer identifies a dashboard component with 500+ lines, 15 methods, and mixed concerns and must assess its impact and suggest corrections. | Additional code inspection effort is incurred to identify and assess the smell during review. |
| P153 | C17 — Regression Testing | After fixing a dashboard component with 500+ lines, 15 methods, and mixed concerns, the team runs regression tests to ensure the change did not break other parts of the application. | Regression testing effort is incurred to verify that the fix did not introduce new issues. |
| P154 | C25 — Test Automation | The complexity introduced by a dashboard component with 500+ lines, 15 methods, and mixed concerns requires additional effort to set up and maintain automated tests for the affected area. | Additional test automation setup and maintenance effort is incurred for the affected area. |

## S18 — Too Many Props

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P52 | C11 — Design Reviews | During a front-end review, a single React component is found to accept many unrelated props for avatar, user info, layout, actions, and display settings. | The team reviews the component interface and decides to split responsibilities and group related props into smaller units. |
| P53 | C01 — Necessary Rework | A comment component grows to accept many props and becomes difficult to modify safely. | The team extracts a smaller subcomponent for related data, updates the prop structure, and retests the UI flow. |
| P54 | C16 — Metrics-Based QA | The team tracks the number of props per component and flags components above the defined threshold. | Extra metric collection and analysis effort is incurred to identify components with overly large interfaces and verify improvement after refactoring. |
| P155 | C10 — Code Inspection | During a code review session, the reviewer identifies a form component receiving 20+ props for layout, behavior, and data and must assess its impact and suggest corrections. | Additional code inspection effort is incurred to identify and assess the smell during review. |
| P156 | C17 — Regression Testing | After fixing a form component receiving 20+ props for layout, behavior, and data, the team runs regression tests to ensure the change did not break other parts of the application. | Regression testing effort is incurred to verify that the fix did not introduce new issues. |

## S19 — Inheritance Instead of Composition

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P55 | C11 — Design Reviews | During a front-end architecture review, a React component hierarchy is found where child components extend a base UI component mainly to reuse rendered structure. | The team reviews the hierarchy and decides to replace inheritance with composition and separate modules for shared non-UI functionality. |
| P56 | C01 — Necessary Rework | A Developer component extends Employee only to reuse common UI output, creating tight coupling between the two. | The team rewrites the design to use composition, updates the involved components, and refactors the shared logic. |
| P57 | C17 — Regression Testing | After converting an inheritance-based component hierarchy into a composition-based design, the team reruns tests on the affected UI flows. | Additional regression-testing effort is incurred to confirm that the refactoring preserved behavior in all previously dependent components. |
| P157 | C20 — Process Quality Appraisal | After encountering a BaseForm component with 5 child components that all extend it repeatedly, the team reviews their development process to understand why this pattern emerged and define corrective actions. | A process-level review is conducted to define corrective actions and prevent recurrence. |

## S20 — Props in Initial State

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P58 | C01 — Necessary Rework | A React component copies props.userName into local state during initialization and keeps rendering the old name even after the parent passes an updated value. | The team removes the duplicated state or redesigns the data flow, updates the component, and retests the affected behavior. |
| P59 | C11 — Design Reviews | During a front-end review, a component is found to keep local state derived from props even though the parent remains the real source of truth. | The team reviews the component design and decides how to restructure state ownership and prop flow. |
| P60 | C17 — Regression Testing | After removing state derived from props, the team reruns tests for scenarios where parent props change over time. | Additional regression-testing effort is incurred to verify that the component now reacts correctly to prop updates. |
| P158 | C12 — Unit Testing | When writing unit tests for the affected component, the team must cover additional edge cases introduced by a profile card using ref(props.userName) that never updates when the parent changes the name. | Additional unit testing effort is incurred to cover edge cases introduced by the smell. |
| P159 | C20 — Process Quality Appraisal | After encountering a profile card using ref(props.userName) that never updates when the parent changes the name repeatedly, the team reviews their development process to understand why this pattern emerged and define corrective actions. | A process-level review is conducted to define corrective actions and prevent recurrence. |

## S21 — Direct DOM Manipulation

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P61 | C11 — Design Reviews | During a front-end review, a React component is found to update UI state by calling document.getElementById(...) and mutating the element directly. | The team reviews the component design and decides how to move that behavior into state/props-driven React updates. |
| P62 | C01 — Necessary Rework | A modal component uses createElement and manual DOM insertion to control part of the UI instead of React-driven rendering. | The team rewrites the component to use React state/rendering patterns, updates the code, and retests the feature. |
| P63 | C17 — Regression Testing | After removing direct DOM calls from a component, the team reruns tests for the affected UI states and event-driven updates. | Additional regression-testing effort is incurred to confirm that the refactoring preserved the intended interface behavior. |
| P160 | C12 — Unit Testing | When writing unit tests for the affected component, the team must cover additional edge cases introduced by a component using document.getElementById to toggle a class instead of reactive state. | Additional unit testing effort is incurred to cover edge cases introduced by the smell. |
| P161 | C24 — System Testing | After fixing a component using document.getElementById to toggle a class instead of reactive state, the team performs end-to-end system testing to verify that the integrated application works correctly. | End-to-end system testing effort is incurred to verify correctness in the full application context. |

## S22 — Force Update

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P64 | C11 — Design Reviews | During a front-end review, a React component is found to call this.forceUpdate() after a UI event instead of relying on state changes. | The team reviews the component's update design and decides how to express the same behavior through normal React state/props flow. |
| P65 | C01 — Necessary Rework | A migrated React screen uses forceUpdate() as a temporary hack to refresh part of the interface. | The team rewrites the update logic, removes the hack, and retests the affected feature. |
| P66 | C17 — Regression Testing | After replacing forceUpdate() with proper state-driven rendering, the team reruns tests for the affected UI states and transitions. | Additional regression-testing effort is incurred to verify that the refactoring preserved the intended behavior. |
| P162 | C24 — System Testing | After fixing a component calling \$forceUpdate() after every data fetch instead of updating reactive state, the team performs end-to-end system testing to verify that the integrated application works correctly. | End-to-end system testing effort is incurred to verify correctness in the full application context. |

## S23 — JSX Outside Render Method

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P67 | C11 — Design Reviews | During a front-end review, a React component is found to generate UI fragments in several helper methods instead of keeping them in render or separate components. | The team reviews the component boundaries and decides how to decompose the UI into smaller reusable components. |
| P68 | C01 — Necessary Rework | A gallery component contains separate methods that each return JSX for comments, images, and surrounding layout. | The team extracts those parts into dedicated components, updates the structure, and retests the affected UI flow. |
| P69 | C16 — Metrics-Based QA | The team tracks the number of non-render methods that return JSX and flags components above the threshold. | Extra metric collection and analysis effort is incurred to identify overly complex UI components and verify improvement after refactoring. |
| P163 | C10 — Code Inspection | During a code review session, the reviewer identifies a component with renderHeader(), renderBody(), and renderFooter() methods each returning JSX and must assess its impact and suggest corrections. | Additional code inspection effort is incurred to identify and assess the smell during review. |
| P164 | C17 — Regression Testing | After fixing a component with renderHeader(), renderBody(), and renderFooter() methods each returning JSX, the team runs regression tests to ensure the change did not break other parts of the application. | Regression testing effort is incurred to verify that the fix did not introduce new issues. |

## S24 — Uncontrolled Components

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P70 | C11 — Design Reviews | During a front-end review, a React form is found to read and clear field values through ref and direct DOM access instead of managing them through component state. | The team reviews the form design and decides how to move field ownership and validation into a controlled component structure. |
| P71 | C01 — Necessary Rework | A comment form uses ref to read the input value and manually reset it after submission. | The team rewrites the form as a controlled component, updates input handling and validation logic, and retests the feature. |
| P72 | C17 — Regression Testing | After converting an uncontrolled form into a controlled one, the team reruns tests for field updates, submission, and conditional validation behavior. | Additional regression-testing effort is incurred to confirm that the refactoring preserved the intended form behavior. |
| P165 | C12 — Unit Testing | When writing unit tests for the affected component, the team must cover additional edge cases introduced by an input field using a ref to read its value on submit instead of v-model. | Additional unit testing effort is incurred to cover edge cases introduced by the smell. |
| P166 | C15 — Acceptance / Integration Testing | During acceptance testing, the team must verify that the flow involving an input field using a ref to read its value on submit instead of v-model works correctly across different scenarios. | Additional acceptance and integration testing effort is incurred to validate the affected user flow. |

## S25 — Large File

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P73 | C11 — Design Reviews | During a front-end review, a single React file is found to contain several related components, many imports, and hundreds of lines of code. | The team reviews the file structure and decides how to separate components and responsibilities into smaller files. |
| P74 | C01 — Necessary Rework | A large checkout-related file mixes multiple components and utility logic in one place, making changes difficult and risky. | The team splits the file, reorganizes the components, and retests the affected behavior. |
| P75 | C16 — Metrics-Based QA | The team tracks LOC, number of components, and number of imports per front-end file and flags files over the threshold. | Extra metric collection and analysis effort is incurred to identify oversized files and verify improvement after refactoring. |
| P167 | C10 — Code Inspection | During a code review session, the reviewer identifies a 500-line Vue file with multiple components and 25+ imports and must assess its impact and suggest corrections. | Additional code inspection effort is incurred to identify and assess the smell during review. |
| P168 | C18 — Documentation | After refactoring the code related to a 500-line Vue file with multiple components and 25+ imports, the team updates internal documentation and developer guidelines to reflect the structural changes. | Documentation is updated to reflect the structural changes made during refactoring. |
| P169 | C17 — Regression Testing | After fixing a 500-line Vue file with multiple components and 25+ imports, the team runs regression tests to ensure the change did not break other parts of the application. | Regression testing effort is incurred to verify that the fix did not introduce new issues. |

## S26 — Prop Drilling

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P76 | C11 — Design Reviews | A top-level component passes user and avatar props through several intermediate components that never use them, only so a deep child can render them. | The team reviews the data-flow design and decides whether to replace the chain with composition or context. |
| P77 | C01 — Necessary Rework | A UI hierarchy requires updates in multiple intermediate components every time the deepest child needs one more prop. | The team restructures the component interfaces and refactors the data-sharing mechanism. |
| P78 | C17 — Regression Testing | After removing a long prop-passing chain, the team reruns tests for the affected parent, intermediate, and leaf components. | Additional regression-testing effort is incurred to verify that all dependent components still receive the correct data. |
| P170 | C20 — Process Quality Appraisal | After encountering a theme prop passed through 4 wrapper components to reach a deeply nested button repeatedly, the team reviews their development process to understand why this pattern emerged and define corrective actions. | A process-level review is conducted to define corrective actions and prevent recurrence. |

## S27 — Duplicated Component

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P79 | C11 — Design Reviews | Two React components render almost the same user card layout, with only minor naming differences. | The team reviews the duplication and decides how to replace both with a shared reusable component. |
| P80 | C01 — Necessary Rework | A Comment component and an Opinion component contain nearly identical JSX and logic. | The team extracts a single generalized component, updates the callers, and refactors the duplicated code away. |
| P81 | C17 — Regression Testing | After consolidating two duplicated components into one shared component, the team reruns tests for all screens that used the old variants. | Additional regression-testing effort is incurred to confirm that the unified component still behaves correctly in all contexts. |
| P171 | C10 — Code Inspection | During a code review session, the reviewer identifies two nearly identical card components in different modules with minor style differences and must assess its impact and suggest corrections. | Additional code inspection effort is incurred to identify and assess the smell during review. |
| P172 | C20 — Process Quality Appraisal | After encountering two nearly identical card components in different modules with minor style differences repeatedly, the team reviews their development process to understand why this pattern emerged and define corrective actions. | A process-level review is conducted to define corrective actions and prevent recurrence. |

## S28 — Low Cohesion

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P82 | C11 — Design Reviews | A React component handles layout, data formatting, input state, validation feedback, and action buttons all in one place. | The team reviews the component boundaries and decides how to separate responsibilities into more cohesive units. |
| P83 | C01 — Necessary Rework | A large component has accumulated several unrelated concerns and has become difficult to understand and reuse. | The team splits the component into smaller cohesive pieces, updates the structure, and refactors the callers. |
| P84 | C17 — Regression Testing | After decomposing a low-cohesion component into smaller units, the team reruns tests for the full interaction flow. | Additional regression-testing effort is incurred to verify that the separated responsibilities still produce the same overall behavior. |
| P173 | C20 — Process Quality Appraisal | After encountering a sidebar component that also manages authentication state and API polling repeatedly, the team reviews their development process to understand why this pattern emerged and define corrective actions. | A process-level review is conducted to define corrective actions and prevent recurrence. |

## S29 — Any Type

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P85 | C01 — Necessary Rework | A Vue component uses ref<any>() for form data. A later change passes an object where a string was expected, causing a silent rendering bug caught only in QA. | The team adds proper type interfaces, fixes the data flow, and retests the form. |
| P86 | C11 — Design Reviews | A codebase audit reveals that 40% of refs and function parameters use any. | Developers and tech leads review the affected components to define type contracts and establish typing guidelines. |
| P87 | C17 — Regression Testing | After replacing any types with strict interfaces, several components fail to compile due to previously hidden type mismatches. | Regression testing is needed to verify that all components still render and behave correctly after the type fixes. |

## S30 — Non-Null Assertions

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P88 | C01 — Necessary Rework | A component accesses user!.profile!.name but the API sometimes returns null for the profile field. Production users see a "Cannot read property of undefined" crash. | The team adds optional chaining, fallback defaults, and retests the user profile flow. |
| P89 | C11 — Design Reviews | Multiple crash reports trace back to !. assertions across different components. | The team reviews nullability contracts for API responses and component props to decide where optional chaining or default values are needed. |
| P90 | C17 — Regression Testing | After replacing !. with ?. and fallback logic, some components now render empty states where they previously crashed. | Regression testing verifies that the fallback behavior is acceptable and no data is silently lost. |

## S31 — Enum Implicit Values

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P91 | C01 — Necessary Rework | A developer adds a new Pending member at the top of a Status enum. All persisted status values in localStorage shift by one, causing users to see incorrect statuses after the update. | The team assigns explicit string values to all enum members, writes a migration for stored data, and retests the affected flows. |
| P92 | C11 — Design Reviews | After the data inconsistency incident, the team reviews all enums in the codebase to decide on a value assignment strategy. | A design review establishes the convention of always using explicit string literals for enums. |
| P93 | C17 — Regression Testing | After assigning explicit values, the team must verify that API payloads, localStorage reads, and switch/case statements still match the expected values. | Regression testing confirms that no comparison or serialization logic broke. |

## S32 — Missing Union Type Abstraction

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P94 | C01 — Necessary Rework | A file-upload component uses isUploading, isPaused, isComplete, hasError, and isRetrying as separate boolean refs. A race condition sets both isComplete and isRetrying to true, showing a contradictory UI state. | The team replaces the booleans with a union type (idle \| uploading \| paused \| complete \| error \| retrying), updates all conditional logic, and retests the component. |
| P95 | C11 — Design Reviews | After the contradictory-state bug, the team reviews the component's state model to define valid transitions. | A design review establishes an enum or union-based state machine to prevent invalid combinations. |
| P96 | C16 — Metrics-Based QA | The team runs UXSniffer and finds 8 components with more than 4 boolean refs each. | Metric-based analysis identifies the worst offenders and prioritizes which components to refactor first. |

## S33 — Multiple Booleans for State

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P174 | C01 — Necessary Rework | A Vue component manages a modal's lifecycle with three booleans: isLoading, isOpen, and isError. A race condition causes isLoading = true and isError = true simultaneously, showing a spinner and an error message at the same time. | The team refactors the booleans into a single modalState: 'idle' \| 'loading' \| 'error' \| 'success' union type, rewrites all conditional rendering, and retests the component. |
| P175 | C11 — Design Reviews | A code review reveals a form component with 5 boolean refs (isSubmitting, isValid, isDirty, hasError, isDisabled) whose interactions are unclear and partially contradictory. | Developers and designers review the component's state model to decide on a proper state machine or enum representation that makes valid transitions explicit. |
| P176 | C17 — Regression Testing | After consolidating 4 boolean flags into a fetchState enum (idle, loading, success, error), all template v-if conditions and watchers that previously checked individual booleans must be rewritten and retested. | Regression testing is needed to confirm that all conditional rendering paths and state-dependent behavior still work correctly after the refactoring. |
| P177 | C12 — Unit Testing | A component with 4 boolean state flags has 24 = 16 possible state combinations. Test authors must determine which combinations are reachable and write cases for each valid path. | Extra unit testing effort is incurred to cover the exponentially growing number of state combinations that the boolean pattern introduces. |
| P178 | C16 — Metrics-Based QA | The team configures a linting rule to flag components with more than 3 boolean refs and tracks the count per component over time. | Extra metric collection and threshold-based analysis effort is incurred to detect the smell and measure improvement after refactoring. |

## S34 — Overly Flexible Props

| PoC | Cost | Scenario | Expected Outcome |
|-----|------|----------|------------------|
| P179 | C01 — Necessary Rework | A reusable <BaseButton> component uses defineProps<Record<string, any>>() and v-bind="\$attrs" to pass all attributes through. A caller passes a misspelled "disalbed" prop that silently does nothing. | The team defines an explicit prop interface (disabled, variant, size), updates all 23 callers to use the correct prop names, and retests each usage. |
| P180 | C11 — Design Reviews | A shared <Card> wrapper component accepts v-bind="\$attrs" with no defined props. Three teams use it differently – one passes layout props, another passes data props, and a third passes event handlers. | The team conducts a design review to define the component's explicit API, decide which attributes to support, and establish a pattern for attribute forwarding. |
| P181 | C17 — Regression Testing | After replacing Record<string, unknown> with a strict ButtonProps interface on a shared component used across 15 views, several callers that relied on passing arbitrary data-* attributes or test IDs through the catch-all break. | Regression testing is needed after fixing all callers to confirm that interactive behavior, accessibility, and test selectors still work correctly across all views. |
| P182 | C10 — Code Inspection | During a code review, the reviewer encounters a <FormField> component that accepts ...rest props and spreads them onto a native <input>. The reviewer must trace which callers rely on the pass-through. | Additional code inspection effort is incurred to assess the impact of the overly permissive interface and identify which callers rely on the pass-through behavior. |
| P183 | C12 — Unit Testing | A <DataTable> component accepts Record<string, any> props. Test authors cannot determine from the type signature which props affect rendering versus which are ignored. | Extra unit testing effort is incurred to reverse-engineer the component's actual interface and cover the relevant prop combinations. |

