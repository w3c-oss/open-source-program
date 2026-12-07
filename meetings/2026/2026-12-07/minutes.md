# Minutes: Open Source Program Community Group (2026-12-07)

## Agenda

* Tooling updates
* Pilot recap
* Governance discussion
* Next meeting

## Attendees

* Ian Jacobs (Chair)
* Andy Seaborne
* elf Pavlik
* Lola Odelola
* François Daoust (Scribe)
* Sylvia Cadena
* Emelia S.
* Benjamin Young
* Niklas Merz

## Tooling updates

Ian: Slack channel for the [W3C OS Program CG](https://www.w3.org/groups/cg/w3c-open-source-program/) has been set up since TPAC; see [#w3c-os-program](https://w3ccommunity.slack.com/archives/C0CLK8U5H5Y).

François: Work on Matrix is ongoing

## Pilot recap

Ian: Two running pilots, Can I VC where we reviewed the roadmap last week, and webmcp-polyfill where there’s a sponsorship opportunity that we’re consolidating into a sponsorship program.

Sylvia: We’re still working on this consolidation.

## Governance discussion

Lola: I’ve been looking at other similar programs. The most comparable thing is the Linux Foundation program. In their thing, the funding comes from their members. Is funding supposed to come from W3C members? Or elsewhere?

Sylvia: Sponsorship at W3C can come from Members as well from non Members. The benefits are more marketing. When they have more benefits than marketing, this can make things more complex. So we’re managing sponsorship this way.

Lola: How does that work for projects that are tightly tied to work happening at W3C? For example, WPT could have been an open source project at W3C.

Sylvia: The sponsorship agreement includes provisions about limiting the influence: no influence in a group charter. If the sponsor is a Member, they can of course participate in the discussions, but that’s unrelated.

elf: I had good experience with NLNet. Sovereign Tech Fund also has some funds that ties open source work with standardization. Exploring ways to integrate with them might be worth looking into.

Ian: One of the goals is to figure out the relationship between this Open Source Program and W3C Membership. There may be considerations linked to the 501(c)(3) status of W3C. We don’t have all the answers now. No particular assumptions that the programs are tied in any way, although we may discover that it’s useful.

Emelia: The fee structure is a common friction point that I encounter when considering work at W3C. More designed for larger organizations. The only alternative that you have is the Invited Expert.

Ian: We’re not putting that barrier for the Open Source Software Program. As a result, the question is about mechanisms for support. Sponsorship, etc.

Benjamin: One of the hopes is to get future IEs in the core work of W3C, so that they can more easily participate in standardization efforts, especially when there is no CG linked to the underlying WG. That could be achieved through the open source program. I have the similar experience as Emelia.

Ian: W3C’s business model will remain out of scope for this group.

Niklas: Being a project owner in the Apache Software Foundation, and ASF being a W3C Member has helped me tremendously to participate.

Ian: We’re now getting comments on how to get people involved in the standardization activities, but the focus here is more on open source software and how to setup the program. Connecting developers to funders can be an example of service. Connecting developers to W3C activities would certainly be another possibility.

Lola: It’s helpful to be very specific about the projects that you expect or want through this type of program. 3 types: standards work that does not have funding. People work on a spec but are not funding. Some people will call that “open source”. CSS AAM, SVG AAM come to mind. ARIA-AT is adjacent to this. Or even BCD to some extent. There, you’re not writing standards, but the work you’re doing is very tied to standards. Last type is projects that do something related to standards, like work done through ActivityPub, Verifiable Credentials.

Ian: [Reads through the program description]. You didn’t quite mention the ReSpec kind of things. Supporting adoption and propping up the standardization effort are explicit goals there. One thing that we heard in April is that they didn’t want an open door for ideas for standardization without spec work.

Sylvia: Back to the sponsorship bits, the program that we’ve been discussing has gotten some feedback from contributors. The types map to funding for the ecosystem, funding for this specific project, and funding for maintainers. Sponsorship program needs to be wide enough.

Ian: Check the document. We punted on some of the questions when we kicked things off. We know we need to address them. Another point is: let’s say there’s a steering committee for the program. Should the steering committee also play a role in the composition of the Board of Directors?

Lola: I’ve been thinking about this since TPAC. The Process does not have any understanding of open source, developer representation, or invited experts rights. There should be representation in the different elected bodies.

Ian: Those elected bodies have purview over some of the activities of the Consortium. Why would the Steering Committee in the open source program also bleed in other parts of the governance?

Lola: I don’t necessarily think that crisp boundaries are a good thing. I will be interested to know how people see AB. I interpret the AB job as advising W3C in general, as it pertains to the Membership. About the Process, code of conduct, membership structure, etc. So it’s important for open source to be represented in the AB. In the TAG, we also often want to have someone in the room who is a builder, who understands the ins and outs of implementing the stuff we’re reviewing.

Ian: The Board of Directors and the Advisory Board started with an official Liaison. In the end, the Board of Directors changed that to an informal coordination between chairs. If the chairs meet once per month, the chair of the OSS steering committee could perhaps be part of the discussion. That would be one way to address this. The point is that the forced liaison did not really work in practice. The bodies will interact. The projects will interact with their support community. There will be dialogs back and forth but the projects are presumably not contributing specification text.

Lola: In terms of standard work, ARIA-AT is open source work. ARIA-AT is a test suite for screen readers. The ARIA-AT CG is overseeing this work. I could see a future where the project contributes spec text. That does not seem inconceivable to me. How do we address that? The hard line between contributing to open source and standards is not as crisp.

Ian: The other example that comes to mind is incubation in CGs, with migration path to standardization. We don’t want to undermine the guarantees. The choice of the Apache license should address some of the IPR issues. If text is worked on in the open source project, it should at least help a bit. I don’t have all of these answers. All the comments are spot on.

Andy: It will be difficult to put any kind of difference between contributing to an open source project and standardization. A CLA covers contribution to W3C. How the sponsorship money gets spent is also relevant. You’ll end up with very complex relationships, possibly on a case by case basis. It’s the individual, rather than the group that should be able to participate in the bodies. I don’t think that the group level makes sense, as they don’t have a common position on things. They provide a pool of contributors.

Emelia: Fediverse enhancement proposals are all open license contributors. We require that the persons who author an FEP join W3C and make the IPR commitments.

Ian: That’s the safe space.

Emelia: Being explicit in the documentation would be a good thing. I note that some bodies such as NLNet may require an open source license, and the W3C Document License is not an open source license.

François: Most groups have transitioned to the software and documentation license. But some WAI groups use Doc license related to regulatory reasons. W3C OS+Doc is OSI-approved.

Benjamin: An SPDX ID is useful.

François: Yes, there’s one for the W3C Software and Document License.

Emelia: Some communication to chairs and members to recommend adoption of the W3C Software and Document License.

Ian: I think the charter templates use OS+Doc by default. (But both are possible.)

Emelia; Doc license may make funding more difficult. Perhaps an explainer would help. 

Ian: Could you create an issue to track this?

Andy: Another thing in this area is trademarks. If you’re forking an open source project, we need to make sure that the fork is not associated with W3C in any way. W3C may become more aware of trademark issues due to this than it is with standards. Licenses allow you to control this.

Ian: We have some wording around that in the program description. That’s the model we have in mind. The tough question is whether we have the resources to enforce the policy.

Andy: Yes, that may be needed.

Lola: Let’s say we have the program in place, with funding as envisioned. W3C may look for funding, and the project may look for funding. There may be a conflict if the same organization that could fund things gets approached by both sources. It can be seen as competition.

Ian: One of the notes that we have talks about that. The expectation would be not to duplicate efforts. We would endeavor to funnel things with W3C. Expectation would be that you would coordinate through W3C.

Lola: Yes, and. The expectation of W3C becoming the funnel for funding may not be good.

Ian: I don’t think that I meant that. This is more about working together towards a common goal.

Lola: I would like to figure out what that coordination looks like. I wouldn’t want conflicts to arise.

Ian: We need a conflict resolution mechanism.

Sylvia: I think that W3C does not have the capacity to pursue funding for specific projects. I would say that coordination is very important. There are financial mechanisms that we cannot apply as 501(c)(3), and it would be in our best interest to coordinate also so that would-be recipients can apply to these mechanisms. We have been collaborating with different organizations on looking for project proposals. It’s all about coordination.

## Next meeting

Ian: I appreciate your feedback. Priorities for this group is the top level Program governance story. Issues are welcome. I propose that we schedule our next call on 25 January at 15:00 UTC
