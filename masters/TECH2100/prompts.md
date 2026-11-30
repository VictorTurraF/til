# TECH2100 Assessment 01 | Prompt and response record

Australian English · Conversations recovered through 30 November 2026

This partial record groups exchanges by topic. **Prompt** indicates a translation of visible wording. **Prompt summary** indicates that only part of the wording or its meaning could be recovered. Response summaries report what the assistant said at the time. Missing replies and notes taken from the diagram are labelled individually.

## Assessment rules and diagram tools

### 1. Use of generative AI

**Prompt**

The TECH2100 Assessment 01 brief says I cannot paste an AI-generated response into my submission, paste assessment instructions into an AI tool or rely solely on AI responses. [Assessment rules paraphrased.]

**Response summary**

The assistant suggested using AI as a tutor to explain concepts and review the student’s own reasoning. It asked whether the assessment involved a written report, Packet Tracer or both.

### 2. Attaching the brief

**Prompt**

Does that include attaching the assessment for you to read?

**Response summary**

The assistant advised describing the task in the student’s own words and checking with the lecturer about permission to upload the original brief.

### 3. Choosing diagram software

**Prompt**

Which tool is better for the network diagrams in this assessment, draw.io or Microsoft Visio?

**Response summary**

The assistant recommended draw.io if either tool was acceptable. It mentioned Cisco symbols, PDF and SVG export, and use on Fedora. It suggested Packet Tracer for simulation.

### 4. Labelling the diagram

**Prompt**

In draw.io, can I add my name and student ID as a watermark in the header and footer of the diagram?

**Response summary**

The reply suggested placing the identifying text on a separate, locked layer and reusing the layout as a template.

### 5. Sizing a text box

**Prompt**

Can I make the width of the text box adjust automatically to fit the text?

**Response summary**

The reply described the Autosize option and the style settings `autosize=1` and `whiteSpace=nowrap`.

## Network architecture and research evidence

### 6. Financial network case study

**Prompt summary**

Find a successful financial-sector network case study, explain what it recommends and give me one strong piece of evidence.

**Response summary**

The reply discussed Dharmawan and Hilman’s (2025) study of migrating a bank’s ATM network to PT XYZ. It covered staged migration, WAN availability and monitoring. Reported availability rose from 98.31% to 99.53%.

### 7. Evidence for models and protocols

**Prompt summary**

Act as an academic researcher and find two separate sources showing which network models or protocols are recommended for a finance and data analytics company. A medium-sized organisation with 150–200 employees would be a plus, as would a comparison.

**Response summary**

The reply discussed Nandhini et al.’s (2026) simulated banking network, which used a three-tier design, VLANs, ACLs and OSPF, and Safari et al.’s (2024) qualitative evidence for EIGRP in banking. It raised a two-tier collapsed core as a design option for the proposed organisation, distinguishing this inference from the studies’ findings.

### 8. Availability target

**Prompt**

In the first study, what does SLA mean? Did they meet the target?

**Response summary**

SLA stands for service level agreement. The availability target was 99.60%. The post-migration figures were 99.50% in December, 99.40% in January and 99.70% in February. February met the target. The average of 99.53% fell 0.07 percentage points short.

### 9. Technical terminology

**Prompt**

Focusing on those two pieces of evidence about models and protocols, could you explain the technical concepts and acronyms?

**Response summary**

The discussion covered hierarchical designs, OSPF and EIGRP, VLANs, inter-VLAN routing, switch virtual interfaces (SVIs), access control lists (ACLs), DHCP and SSH.

### 10. Structuring the recommendations

**Prompt**

How could I approach a section on recommended models and protocols using those two sources? I could add another source if that makes sense.

**Response summary**

The reply suggested introducing hierarchical design, describing the banking simulation, presenting the researchers’ routing recommendation and then justifying a choice for the case organisation. The preliminary design considered a collapsed core, VLANs and subnets, access controls, redundant links and OSPF where dynamic routing was needed.

### 11. Understanding Cisco’s two architectures

**Prompt**

What are Cisco’s three-tier and two-tier architectures? Please explain them using reliable sources so I can understand them and explain them in my assessment.

**Response unavailable**

The original reply could not be recovered.

### 12. Drawing both options

**Prompt**

Could you generate draw.io XML showing these two scenarios? I think it would be worth using in the assessment. [The selected passage described the three-tier banking example and a two-tier alternative for a smaller deployment.]

**Response unavailable**

The original reply could not be recovered.

### 13. Citing hierarchical design benefits

**Prompt**

Where can I find those benefits? Is there a Cisco document? How do I cite it? [The selected passage referred to the benefits of hierarchical architecture.]

**Response unavailable**

The original reply could not be recovered.

### 14. Identifying the first reference

**Prompt**

How do I cite the first reference in the text?

**Response unavailable**

The original reply could not be recovered.

### 15. Clarifying the PT XYZ reference

**Prompt**

The very first one, the PT XYZ study.

**Response summary**

The reply identified Dharmawan and Hilman (2025), ‘ATM network infrastructure migration strategy from bank to PT XYZ’, and gave the citation (Dharmawan & Hilman 2025, p. 415) for the availability figures.

### 16. Citing the Equifax report

**Prompt**

And what about the Equifax study?

**Response summary**

The reply identified the U.S. Government Accountability Office’s 2018 report on the 2017 Equifax breach, GAO-18-559. It pointed to (U.S. Government Accountability Office 2018, p. 16) for the segmentation finding.

## Routing protocols and segmentation

### 17. Presenting a researcher’s recommendation

**Prompt summary**

How can I present the researchers’ recommendation in section 3? Please guide me without writing the section for me.

**Response summary**

The reply distinguished two types of evidence. Safari et al. (2024) considered EIGRP suitable for banking, drawing on qualitative evidence including the Miwand Bank case. Nandhini et al. (2026) implemented and tested OSPF in a simulated banking network.

### 18. Working with quotations

**Prompt summary**

Could you give me useful excerpts from the sources?

**Response summary**

Recovered passage, translated: “Which protocol do the authors recommend?” The reply quoted Safari et al.’s description of EIGRP as “a suitable routing option for health care and banking” and drew attention to the word “suitable”. It also cited “fault tolerance and fast convergence” as priorities raised by the professionals consulted.

### 19. Explaining the business impact

**Prompt summary**

How can I express what matters to the company while the network reorganises after a link fails, if another path is available?

**Response unavailable**

The original reply could not be recovered.

### 20. Reading the comparison table

**Prompt summary**

Could you explain the OSPF and EIGRP comparison table in detail?

**Response summary**

The recovered table covered dynamic routing, convergence, equal-cost and unequal-cost load balancing, multi-vendor interoperability, Internet Standards Track status and the banking evidence for each protocol.

### 21. Reusing the quotation format

**Prompt summary**

Let’s call this ‘Format A’ for useful quotations.

**Response summary**

The reply recorded the format as a question, a short quotation in its original language with the source and location, an interpretation in Portuguese and a guiding question. It distinguished findings that researchers observed, tested or recommended.

### 22. Evidence for segmentation

**Prompt**

Give me two strong pieces of evidence to support section 3, ‘Network Segmentation and Security’.

**Response summary**

The reply cited the GAO’s Equifax investigation as an example of attackers reaching additional databases containing personal information. It paired this with Australian Signals Directorate guidance on controlling communication flows according to business needs and risk.

### 23. Referencing the segmentation sources

**Prompt**

How do I reference both of them?

**Response summary**

The reply supplied Kaplan Harvard entries for GAO-18-559 and the ASD’s ‘Network segmentation and segregation – Overview’. Its in-text examples were (U.S. Government Accountability Office 2018, p. 16) and (Australian Signals Directorate 2026).

## Equipment and bandwidth

### 24. Selecting equipment

**Prompt summary**

What evidence supports the choice of network equipment for this financial consulting and analytics company?

**Response summary**

The reply discussed managed access switches, Layer 3 switches and an enterprise firewall. For an on-premises analytics cluster, it discussed top-of-rack switches and 10 Gb/s or faster server connections, drawing on Nandhini et al., Chowdhury et al., FFIEC and Cloudera.

### 25. Interpreting the existing 500 Mb/s

**Prompt summary**

The case says the allocated 500 Mb/s is insufficient for the speed and volume of data required. What does that tell me about the bandwidth I should recommend?

**Response summary**

The reply used the case to establish the existing constraint. It said sizing a replacement required knowing where the traffic flowed, its peak volume and how quickly transfers had to finish. It noted that the banking simulation did not establish a minimum bandwidth.

### 26. Finding the server link specification

**Prompt summary**

Where does Cloudera specify the bandwidth between a server and the rack switch?

**Response summary**

The reply cited Cloudera’s 2022 on-premises reference architecture, p. 11, for a connection of 10 Gb/s or more per server to the top-of-rack switch. The rack switch’s uplink is shared and is sized separately.

### 27. Meaning of uplink

**Prompt summary**

Does ‘uplink’ mean the internet connection?

**Response summary**

In the rack example, the uplink connected the rack switch to a central network switch. This could be an internal connection. The case did not identify where the stated 500 Mb/s limit applied.

### 28. Running Cloudera locally

**Prompt**

Can Cloudera run locally as well, on an on-site server?

**Response summary**

The reply explained that Cloudera could run on physical servers in an on-premises cluster. Data exchanged between local nodes could use 10 Gb/s server links even if the organisation had a slower internet connection.

## Network topology diagram

### 29. Requesting the design

**Prompt summary**

Based on our research, prioritise the rack switch, a local analytics cluster with 10 GbE connections, Layer 3 core and distribution switches, managed access switches, VLANs, OSPF, DHCP if OSPF does not assign addresses, and an enterprise firewall. The case involves congestion at peak demand, delayed transactions and disruption to real-time analysis.

**Response summary**

The reply delivered TECH2100-topology.drawio with ‘Campus’ and ‘Rack and VLANs’ tabs. It showed a local cluster, paired rack switches and 10 GbE server connections. The 40 GbE uplinks were a sizing assumption. The diagram also assumed the 500 Mb/s link was the internet connection.

### 30. Reading the diagram

**Prompt**

Wow, that got complicated! Could you explain each part of the diagram? There’s no need to generate another one. I’ll work on the one you made and simplify it based on my understanding.

**Response summary**

The reply walked through the campus and rack, the core and distribution layers, access switches, VLANs, DHCP relay, OSPF, ACLs, 802.1Q trunks and RSTP. It distinguished the local cluster links from the proposed uplinks.

### 31. Considering 2.5 GbE

**Prompt**

Why not use 2.5 GbE?

**Response summary**

The reply suggested that 2.5 GbE could suit analysts’ workstations that transfer large files locally. It retained 10 GbE for the cluster server connections and noted that 1 GbE might suffice for routine transaction workstations.

### 32. Understanding VLAN 50

**Prompt**

What does ‘Service hosts – VLAN 50’ mean?

**Response unavailable · Diagram note**

The diagram labels VLAN 50 ‘Application and DHCP services’ and identifies the service hosts as the DHCP pair and finance application.

### 33. Understanding VLAN 99

**Prompt**

What is VLAN 99? Is it for management?

**Response unavailable · Diagram note**

The diagram labels VLAN 99 ‘Infrastructure management’ and restricts administrative access.

### 34. Purpose of the rack switch

**Prompt**

Why do we actually need the rack switch?

**Response summary**

The reply traced a transfer from server A through the rack switch to server B. That traffic could stay within the rack, and a second rack switch could provide an alternative path if one failed.

### 35. Drawing the rack boundary

**Prompt**

Where do I find that dotted box in draw.io?

**Response summary**

The reply suggested inserting a rectangle, removing its fill, choosing a dotted or dashed line under Style, then using Arrange → To Back to place it behind the equipment.

## Ethics, generative AI and presentation

### 36. Ethical implications

**Prompt**

Act as an academic researcher and give me a reference that covers ethical concerns associated with a network project for finance and analytics.

**Response summary**

The reply cited de Montjoye et al. (2015), ‘Unique in the shopping mall: On the reidentifiability of credit card metadata’. It reported that four purchase data points identified 90% of the 1.1 million people in the study and gave the citation (de Montjoye et al. 2015, p. 536).

### 37. Generative AI considerations

**Prompt**

Act as an academic researcher and give me a reference that discusses the use of generative AI in a network project for finance and analytics.

**Response summary**

The reply cited Shabsigh and Boukherouaa (2023), *Generative artificial intelligence in finance: risk considerations*, IMF Fintech Notes 2023/006. It connected the risk of exposing financial data through public AI tools to the project and cited page 5.

### 38. Kaplan Harvard reference list

**Prompt**

Could you give me the Kaplan Harvard reference list for the sources I’ve consulted so far, formatted for the appendix?

**Response summary**

The reply provided a ‘Reference List’ and suggested placing it before the appendices. Sources included Cisco, Cloudera, Juniper, the ASD, GAO, RFC 2328, RFC 7868 and academic studies. It advised retaining works cited in the text, tables or captions and checking access dates.

### 39. Presenting strengths and weaknesses

**Prompt**

Could you give me an idea of how to put together a table of strengths and weaknesses?

**Response summary**

The reply suggested three columns: ‘Design decision’, ‘Strength’ and ‘Weakness or limitation’. Its examples were departmental VLANs, OSPF with redundant links and 10 GbE connections for the analytics cluster. It suggested linking each point to a decision visible in the diagram.
