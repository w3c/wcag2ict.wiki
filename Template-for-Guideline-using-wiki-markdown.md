### Guideline @@ x.x: guideline name @@
From [Guideline @@ x.x @@](@@ URL for guideline @@):

> @@ Copy in text of the Guideline and format, if needed, using markdown. @@

#### Additional Guidance When Applying Guideline @@ x.x @@ to Non-Web Documents and Software:
In WCAG 2.2, the Guidelines are provided for framing and understanding the success criteria under them but are not required for conformance to WCAG. Guideline @@ x.x @@ applies directly as written.

Intent from [Understanding Guideline @@ x.x @@ in Understanding WCAG 2.2](@@ URL for Understanding Guideline x.x @@). 
**_NOTE: Editors will add in code for the expandable section using content from the understanding below._**

> @@ Copy in text from the Understanding Guideline x.x and format using markdown, if needed. @@
____________________________________________________________________________
## Example guideline using the template
### Guideline 1.3: Adaptable
From [Guideline 1.3](https://www.w3.org/TR/WCAG22/#adaptable):

> Create content that can be presented in different ways (for example simpler layout) without losing information or structure.

#### Additional Guidance When Applying Guideline 1.3 to Non-Web Documents and Software:
In WCAG 2.2, the Guidelines are provided for framing and understanding the success criteria under them but are not required for conformance to WCAG. Guideline 1.3 applies directly as written.

Intent from [Understanding Guideline 1.3 in Understanding WCAG 2.2](https://www.w3.org/WAI/WCAG22/Understanding/adaptable#intent). 

> The purpose of this guideline is to ensure that all information is available in a form that can be perceived by all users, for example, spoken aloud, or presented in a simpler visual layout. If all of the information is available in a form that can be determined by software, then it can be presented to users in different ways (visually, audibly, tactilely etc.). If information is embedded in a particular presentation in such a way that the structure and information cannot be programmatically determined by the assistive technology, then it cannot be rendered in other formats as needed by the user.
>
> The Success Criteria under this guideline all seek to ensure that different types of information that are often encoded in presentation are also available so that they can be presented in other modalities.
> * the way the parts of a Web page are organized in relation to each other; and the way a collection of Web pages is organized
> * rendering of the content in a form that can be perceived by users
____________________________________________________________________________
### Caveats to using GitHub wikis
- There are difficulties if multiple people try to directly edit the same page at the same time. Changes can get lost when this happens. So if multiple people are working on a Wiki page, they must coordinate or have a designated scribe to prevent information loss.
- There are no commenting capabilities in Wikis, so we'd have to devise methods of communicating comments. Some methods I've seen:
    - surrounding changes with specific markings to call attention to them. This could also be accompanied by a "clean" version with the changes incorporated for easier reading in context. Example: "@add@ some new text @/add@" and "@remove@ some unwanted text @/remove@". 
    - Use _**bold, italicized**_ text for the changes. However, it is difficult to show deletions using this method.
    - providing before and after versions of changes so readers can compare the two versions.
    - Or we could simply wait until the editors have incorporated the changes into a pull request where the Task Force can review and comment.

If you know of other GitHub wiki caveats or have other ideas of using the wiki and communicating comments, add them to this list.
