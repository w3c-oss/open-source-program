# What we hope to learn through pilots

We hope to gain insights on the topics below through pilots. We welcome pull requests on this document to add considerations.

 
## Governance topics

### Program governance

* How does governance of an open source program relate to other areas of governance at W3C, and in particular the Membership?
* Are there any implications on representation in the Board of Directors based on a new set of stakeholders independent of Membership?
* Which [W3C operational principles](https://www.w3.org/TR/w3c-vision/#op-principles) apply directly to an open source program and which do not?

### Project governance

Open source projects should be as self-governing as possible.

* What should be a minimal set of requirements for project governance (e.g., adherence to the W3C code of conduct and antitrust and competition policy, rules regarding the use of the W3C brand)?
* Will there be a requirement for transparency of decision making (e.g., everything is public by default, with the exception for security vulnerabilities)?
* Should there be an appeal path for technical disputes within a project? For process disputes? What would such a path look like?
* What would we expect to be “chartered” for every project (if any)? Examples:
  * Who gets to decide who gets what privileges on the main code base or supporting infrastructure (if any)? How do these privileges get updated?
  * How does the project prioritize features/bug fixes?
  * What is the policy regarding AI-generated contributions?
    * Does that policy distinguish assistance from authorship: a human author who understands and can explain every line, with the tool's part recorded as provenance (for example an `Assisted-by:` trailer, as the Linux kernel and OpenSSL ask)?
    * Does it cover reports, reviews and discussion as well as code?
    * How does it treat contributors who rely on AI assistance to write in a second language, or because of a disability?
    * Should a project state its rules for AI agents in a file agents read (for example `AGENTS.md`), and is that file part of its governance documents?
  * What versioning/release mechanisms are projects expected to use?
* What type of governance will be appropriate for projects that involve or are used by multiple SDOs in the ecosystem (e.g., tools used by multiple organizations)?

### Licensing topics

* We anticipate that different projects will have different licensing needs or preferences. We expect to have some diversity of licensing. For CanIVC we plan to use Apache 2.0 and will learn from this choice. In the longer term we are likely to document some principles to help guide licensing decisions.
* For the CanIVC project we are experimenting with gathering contributor agreements (CLA) for the purpose of making it easier for W3C to relicense the aggregate of contributions (if that proves necessary). We recognize that collecting CLAs creates friction for some contributors (e.g., because they may need to do more to consult with legal departments) and there is a small cost to managing those CLAs for W3C. Through the pilot we hope to gain a better understanding of tradeoffs. 
   * Another question: our expectation is that it will be public knowledge who signed the CLA for a given project. We welcome feedback on that choice.
* How does the contributor agreement apply to AI-assisted contributions? The W3C Open Source ICLA asks that each contribution be the contributor's "original creation"; OpenSSL's ICLA 1.1 (June 2026) added clauses for this case.
* What does a project that changes licence on entering the program (for example MIT to Apache 2.0) need from its earlier contributors, and from an individual contributor with no employer or legal entity behind the work?

## Project lifecycle

* How do we choose which projects to bring into the program (and which we do not)?
* What makes a project "community-driven" in terms a proposer can check before applying (for example independent maintainers, the groups that use it, or the decision of a supporting Community Group)?
* Is there a path for a tool that W3C groups already use, but that one person maintains today, to grow into the program (for example incubation in a Community Group's repository first)?
* How are choices made to change the status of the project (e.g., to “advance it” in the program to a more mature state in its lifecycle, or to archive it)?
* At this early stage in the development of an open source program we do not have a crisply-defined definition of project lifecycle. For comparision, see the [Linux Foundation open source project lifecycle](https://www.linuxfoundation.org/blog/blog/the-lifecycles-of-open-source-projects) and the [Apache Project Maturity MOdel](https://community.apache.org/apache-way/apache-project-maturity-model.html). We anticipate developing a lifecycle for projects at W3C but need more experience, and the relationship to a future governance model.

## Security considerations

* How will W3C handle vulnerability reports? W3C has mechanisms in place for reports related to its own IT systems, and to chartered groups and their specifications. Do those suffice or will more be needed?
  * Update: The W3C staff is working on a general-purpose security disclosure mechanism.
* How will the disclosure mechanism handle vulnerability reports prepared with AI tools (volume, proof, a proposed fix)? See "Securing Open Source in the Age of AI: A Practical Guide" (OpenSSF, May 2026).

## Regulatory considerations

* Does W3C need to fulfill the requirements of a Steward under the Cyber Resilience Act?
* How do we consider restricted entity requirements?

## Resource considerations

* What resources can this program bring to W3C (new communities, new sources of funding, etc.)?
* What level of staff commitment is necessary to grow the program?
* What can the program offer a project that asks for no funding, only to be known by the W3C groups that could use it, and can it do so by default, without each maintainer having to ask (for example a listing of tools that groups use, or a mention in the spec tooling digest)? W3C's mail policy asks contributors not to announce across lists.

## Branding and communications considerations

* How will we talk about and distinguish three W3C programs: standardization, incubation, and open source?
