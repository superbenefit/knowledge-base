---
group: dao-primitives
title: DAO Primitives Conceptual Framework
description: A comprehensive framework for designing decentralized organizations as networks of small autonomous teams
publish: true
type: guide
tags:
  - cell
  - dao
  - roles
  - tasks
  - group-phase
  - group-state
---

The Primitives Framework provides a systematic approach to designing and implementing decentralized organizations as purpose-aligned networks. Building on the overview provided in the [DAO Primitives Project](docs/dao-primitives/index.md), this framework offers a deeper exploration of the key concepts, dimensions, and components that enable effective decentralized coordination.

Our current organizational models were optimized for an era of industrial production and hierarchical management, creating structures that excel at efficiency but struggle with complexity, adaptability, and equitable value distribution. As our societal challenges grow increasingly complex and interconnected—from climate change to economic inequality—we need [coordination](data/concepts/coordination.md) systems that can harness diverse perspectives, adapt quickly to emerging conditions, and align human activity with regenerative outcomes. 

We developed the DAO Primitives project around **[purpose](data/concepts/purpose.md)-aligned networks of small autonomous [teams](data/concepts/teams.md)** as a conceptual starting point for designing decentralized organizations. The DAO primitives allow communities of all kinds to build their own purpose aligned networks that can act in deliberate coherent ways to create better futures for everyone who participates in them.

## Understanding the Framework

The Primitives Framework helps organizations design coordination systems by providing **organizational patterns** (structural building blocks like DAOs, Cells, Roles, Tasks) and **dimensional lenses** (assessment tools for Phase, Scale, and State). These are un-opinionated components that can be combined and configured to create governance and operational systems tailored to specific contexts and needs.

Unlike prescriptive frameworks that dictate how organizations should be structured, this approach offers maximum flexibility while maintaining coherence and interoperability. It enables experimentation with novel forms of [coordination](data/concepts/coordination.md) that can potentially outperform traditional organizational models.

> **Note on "Primitives"**: The framework uses "patterns" to describe organizational structures (DAOs, Cells, Roles, Tasks) and reserves "primitives" for technical implementation tools (smart contracts, tokens, governance protocols). The framework helps you understand your organizational structure before selecting technical primitives to implement it.

The framework addresses a crucial challenge: **how can decentralized networks scale while balancing efficiency with innovation, autonomy with alignment, and flexibility with coherence?**


## Framework Components

At its core, the Primitives Framework is built around two complementary elements:

1. **Dimensional Lenses**: Three key perspectives - Group Phase, Group Scale, and Group State - that help assess and understand organizational contexts
2. **Organizational Patterns**: Fundamental building blocks - DAOs, Cells, Roles, and Tasks - that can be combined to create tailored organizational systems

Together, these elements provide a flexible yet coherent approach to designing decentralized organizations that can harness collective intelligence while maintaining purpose alignment across diverse and distributed teams.

## Organizational Context

Organizational context includes all structured information about a group—how many people participate, what developmental stage they're in, what values guide their decisions, how they govern themselves, and how they coordinate their work. This information helps both group members and external collaborators understand the group's current reality and make informed decisions about appropriate tools, processes, and governance patterns.

Keeping organizational context visible across a social network (through published [group state](docs/dao-primitives/primitives-framework/guides/design/group-state.md) documentation) builds collective intelligence and shared trust in the composition and functionality of the systems we participate in. Clear context also enables better pattern and primitive recommendations tailored to specific needs, using various frameworks and toolkits for evaluation and selection.

### Contextual Lenses

We can bring various lenses to the interpretation of organizational context. Contextual lenses allow us to gain nuanced, predictably-structured insights from the information we have about an organization based on a few key data points. By collecting this information early on, we're able to use these contextual lenses as analytical aids throughout the project lifecycle and beyond.

Any number of lenses can be used to analyze organizational context. A few contextual lenses we use at SuperBenefit are Scale, Phase and Values. This enables us to analyze decision areas such as delegation, tool selection and resource allocation with specific consideration for the capacity, developmental maturity and overall values-alignment of agents and systems within our network.

#### [Group Scale](docs/dao-primitives/primitives-framework/guides/discovery/group-scale/index.md)
Group Scale acknowledges that the size and complexity of a group fundamentally affects how it functions. Different scales require different approaches to communication, decision-making, and coordination.

Organizations operate at four distinct scales:

- **[Collaboration Scale](docs/dao-primitives/primitives-framework/guides/discovery/group-scale/collaboration-scale.md)** (sub 10 people): High-bandwidth, synchronous communication with direct relationships
- **[Coordination Scale](docs/dao-primitives/primitives-framework/guides/discovery/group-scale/coordination-scale.md)** (10-150 people): Multiple teams or structured working relationships requiring explicit coordination mechanisms
- **[Constituency Scale](docs/dao-primitives/primitives-framework/guides/discovery/group-scale/constituency-scale.md)** (100s +): Broader communities requiring large scale governance mechanisms
- **[Network Scale](docs/dao-primitives/primitives-framework/guides/discovery/group-scale/network-scale.md)** Interconnected networks of organizations

Most contexts require organizations operate at multiple scales simultaneously, with different functions happening at different scales. Designing appropriate coordination mechanisms for each scale.

Most contexts require organizations operate at multiple scales simultaneously, with different functions happening at different scales. The DAO primitives framework helps design appropriate coordination mechanisms for each scale.

Learn more about [Group Scale](docs/dao-primitives/primitives-framework/guides/discovery/group-scale/index.md)

#### [Group Phase](docs/dao-primitives/primitives-framework/guides/discovery/group-phase/index.md)

Group Phase recognizes that organizations evolve through distinct developmental stages, each with its own characteristics and needs. Understanding where a group is in its journey helps select appropriate tools, practices, and structures.

Five key phases:
- **[Conversation Phase](docs/dao-primitives/primitives-framework/guides/discovery/group-phase/conversation-phase.md)**: Initial exploration and idea generation focus on open dialogue, relationship building, and establishing shared vision before formal structures emerge
- **[Formation Phase](docs/dao-primitives/primitives-framework/guides/discovery/group-phase/formation-phase.md)**: Establishing basic structure and roles with minimal formality, emphasizing trust-building and defining initial procedures for group operation
- **[Organization Phase](docs/dao-primitives/primitives-framework/guides/discovery/group-phase/organization-phase.md)**: Implementing formal structures, defined processes, and governance mechanisms to create sustainable and scalable organizational systems
- **[Iteration Phase](docs/dao-primitives/primitives-framework/guides/discovery/group-phase/iteration-phase.md)**: Ongoing execution and evolution, with groups operating at full capacity while iterating and improving based on feedback
- **[Completion Phase](docs/dao-primitives/primitives-framework/guides/discovery/group-phase/completion-phase.md)**: Concluding initiatives, capturing learnings, and transitioning resources when projects or groups reach their natural conclusion

Learn more about [Group Phase](docs/dao-primitives/primitives-framework/guides/discovery/group-phase/index.md)

#### [Group Values](docs/dao-primitives/primitives-framework/guides/discovery/group-values.md)

Group Values represents the priorities by which groups make decisions when navigating challenging trade-offs between different qualities. Every organization faces tensions—balancing inclusion with efficiency, transparency with privacy, autonomy with alignment. Values clarify which qualities take precedence when these tensions arise, helping groups make consistent decisions that reflect their core commitments rather than defaulting to expedience or individual preference.

Understanding a group's values is essential for selecting appropriate governance patterns and primitives. A group that values radical transparency over operational efficiency will choose different coordination tools than one that prioritizes speed of execution. The [Blockchain Governance Toolkit](data/links/The%20Blockchain%20Governance%20Toolkit.md) provides helpful frameworks for articulating these values and understanding their implications for governance design.

### [Group State](docs/dao-primitives/primitives-framework/guides/design/group-state.md)

Organizational context can be expressed as [Group-State](docs/dao-primitives/primitives-framework/guides/design/group-state.md). This could be a single document, an API, a website, a dashboard, or anything else which expresses a group's organizational context in a useful way. Examples include a [governance.md file](https://governance.md/) for an open-source project, a [DAO governance state repository](https://state.allinforsport.org/), a [cell nucleus](https://state.allinforsport.org/governance/operations/cells/tech-365-sarreya), a [DAOIP-2](https://github.com/metagov/daostar/blob/main/DAOIPs/daoip-2.md) compliant API gateway, or any number of other resources which help to locate timely, authoritative sources of key organizational context.

Group State consists of many parameters containing structured information (or, more often, pointers to such information) about a group's organizational context. A group can track any state parameters they please. and these parameters can be organized in any number of ways. In the DAO primitives framework, we organize the various parameters of Group State into three key categories:

Group State focuses on how having a transparent organizational state for each entity in a network, enables effective coordination in decentralized systems. For groups to interact effectively without centralized control, they need clear interfaces that make them interoperable and universally addressable.

In the DAO primitives framework Group state consists of three core components:

- **Purpose**: Why the group exists and what it aims to achieve
- **Practice**: How the group operates and makes decisions
- **Progress**: How the group tracks, measures, and communicates its activities

This state documentation serves as a "public interface" that enables both internal coherence and external coordination. It allows groups to have an existence that is both independent from the larger network and integrated into it through agreements with other entities.

Learn more about [Group State](docs/dao-primitives/primitives-framework/guides/design/group-state.md)


## Patterns & Primitives

Building on these contextual lenses, the framework identifies fundamental building blocks that can be combined to create organizational systems:

### 1. Core Conceptual Primitives


At the highest level, three foundational organizational primitives:

- **Agents**: Individuals, teams, or organizations with animating purpose and internal agreements
- **Agreements**: Commitments within and between entities that enable coordination
- **Networks**: Clusters of entities animated by shared purpose and common agreements

### 2. Organizational Components (Trust Zones)

Although the above conceptual framework could be used to design a wide range of different governance and operational structures, the Primitives Framework leans heavily on the following 4 organizational patterns:

1. **[DAOs](data/concepts/daos.md)**: Purpose-aligned networks of small autonomous teams
2. **[Cells](data/resources/patterns/cells.md)**: Teams of fewer than 10 people collaborating on specific ongoing activities
3. **[Roles](data/concepts/roles.md)**: Sets of responsibilities, permissions, and accountabilities held by individuals or entities
4. **[Tasks](data/concepts/tasks.md)**: Defined pieces of work with clear deliverables delivered by individuals or entities

These patterns can be combined in various ways to create organizational systems tailored to specific contexts and needs. Their power lies in their flexibility and composability while maintaining coherence that enables interoperability. When ready for implementation, these patterns are realized using technical primitives like smart contracts, governance protocols, and coordination tools.

## Group Facilitation

The [Group Facilitation Guide](docs/dao-primitives/primitives-framework/guides/index.md) provides a structured methodology for applying these concepts to real-world organizational challenges.

The facilitation process typically involves:

1. **Assessing Context**: Understanding the group's current phase, scale, and state
2. **Identifying Needs**: Determining the most pressing challenges and opportunities
3. **Selecting Patterns**: Choosing appropriate organizational patterns from the [Pattern Library](docs/dao-primitives/implementation/patterns/index.md)
4. **Implementing Solutions**: Adapting and applying these patterns to the specific context
5. **Evolving & Iterating**: Continuously refining the approach based on feedback

## Framework Applications

The Primitives Framework can be applied to diverse organizational contexts:

### New Organization Design

For groups creating new decentralized organizations, the framework provides:

- A structured approach to designing governance and operational systems
- Guidance on selecting appropriate patterns for the group's phase and scale
- Templates and tools for implementing key organizational components

### Existing Organization Evolution

For established organizations looking to become more decentralized, the framework offers:

- Diagnostic tools for assessing current structures and practices
- Incremental pathways for transitioning toward more distributed models
- Compatible patterns that can be integrated with existing systems

### Inter-organizational Coordination

For networks of organizations working together, the framework provides:

- Shared language and concepts for designing collaborative structures
- Interoperability standards that enable effective coordination
- Scalable governance patterns for managing network-level decisions
- See [RPP Governance Design Case Study](docs/dao-primitives/primitives-framework/studies/rpp-governance-case-study.md)

## Enabling Collective Intelligence

A central goal of the framework is to enable emergent collective intelligence in decentralized networks through three key mechanisms:

**Permissionless Network Access**: As outlined in [Minimum Viable Permissionless-ness](docs/dao-primitives/articles/Minimum Viable Permissionless-ness.md), the framework emphasizes essential freedoms - the freedom to work on something without permission, the ability to attract collaborators, and the right to propose to the broader network. These freedoms enable knowledge from individuals working "close to reality" to influence strategy and resource allocation through decentralized governance rather than centralized decision-making.

**Transparent State Documentation**: Clear documentation of group state (Purpose, Practice, Progress) creates the transparency needed for decentralized coordination. By making purpose, practices, and progress visible, organizations enable self-organization around emerging opportunities, autonomous yet aligned decision-making, and effective collaboration across teams and entities.

**Multi-scale Governance**: The framework's attention to different scales enables organizations to implement appropriate governance mechanisms at each context - from high-context, relationship-based collaboration at small scales to explicit role-based coordination at medium scales to democratic, representative governance at larger scales. This multi-scale approach achieves both the efficiency benefits of structured coordination and the innovation benefits of autonomous experimentation, with capture resistance through fewer governance concentration points and flexibility to respond to changing contexts.

## Further Exploration

The framework is supported by a rich ecosystem of related resources:

- The [Pattern Library](docs/dao-primitives/implementation/patterns/index.md) provides reusable solutions to common organizational challenges
- The [Implementation](docs/dao-primitives/implementation/index.md) section offers practical guides and case studies
- The [Resources](docs/dao-primitives/resources/index.md) section provides templates and tools for implementation

Together, these resources form a comprehensive toolkit for designing, implementing, and evolving decentralized organizations that can effectively harness collective intelligence while maintaining purpose alignment.
