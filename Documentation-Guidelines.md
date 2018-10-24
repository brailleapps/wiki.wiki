
## Write for the audience
The maintainer of the documentation should keep the audience in mind when adding, moving or modifying content, in order to:
- help people find the information they need as quickly as possible
- maintain the reader's interest throughout the text
- increase the likelihood that adjacent topics are of interest to the audience of the topic in question

For this purpose, the order of the topics have been changed slightly compared to the blog post "[Agile software architecture documentation](http://www.codingthearchitecture.com/2016/05/31/agile_software_architecture_documentation.html), see below.

_Audience: Technical and non-technical people, inside and outside of the immediate software development team_
- Context
- Functional Overview
- Constraints

_Audience: Technical people in the software development team_
- Quality Attributes [this topic was moved down]
- Principles
- Software Architecture
- Code
- Development Environment [this topic was moved up]

_Audience: Technical people in the software development team along with others that may help deploy, support and operate the software system_
- Data
- Infrastructure Architecture
- Deployment
- Operations and Support
- Decision Log

## Document the present
Documentation often becomes a vague mix of historic records, present state and future plans. While this is understandable and (to an extent) inevitable, this documentation aims to describe the present. Exceptions should be obvious from context or explicitly stated, see for example:
  * [[History|History]]
  * [[Future Direction|Future-Direction]]

If a piece of information is presently inaccurate, it should either be removed or given the appropriate time framing. Avoid mixing information about past, future and present as much as practically possible.
