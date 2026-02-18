<h2><b>1. Introduction</b></h2>This document defines when a new repository should be created for a new site or project.<br>Its purpose is to reduce ambiguity, avoid inconsistent decisions, and align teams on clear criteria.<br>This guide is intended for engineering, product, and design stakeholders involved in planning or approving new initiatives.<br><br>The goals are to:<br><ul><li>Ensure consistent repository decisions</li><li>Reduce unnecessary fragmentation</li><li>Maintain or increase development velocity</li><li>Balance autonomy with long-term maintainability</li></ul>


<h2><b>2. Background &amp; Context</b></h2>Repository boundaries directly affect ownership, delivery speed, and operational cost.<br>They influence how teams plan work, ship changes, and maintain systems over time.<br><br>Too many repositories introduce overhead:<br><ul><li>Increased coordination between teams</li><li>Duplication of logic, tooling, and patterns</li><li>Slower onboarding</li><li>Fragmented ownership and standards</li><li>Slower platform wide updates</li></ul><br>Overly large or monolithic repositories create different problems:<br><ul><li>Release and deployment conflicts</li><li>Higher cognitive load</li><li>Competing priorities in a shared backlog</li><li>Slower iteration for initiatives that need focus</li><li>Unintended overlapping access permissions</li></ul><br>The intent is not to minimize or maximize repository count, but to choose wisely when to create a new one or not.<br>

<h2><b>3. Criteria for Creating a New Repository</b></h2>

A new site repository should be considered if <b>two or more</b> of the following statements are true.<br><br><b><u>The project spans more than one parent product / business direction</u></b><br>Initiatives that cut across products (e.g., DC, CC, Express) often require decoupled roadmaps. Hosting cross-product content in a single product repository increases architecture complexity and long-term maintenance cost.<br><br><b><u>The site requires a substantially different design or lack of a design system</u></b><br>Major UX or UI differences from the parent experience usually indicates different constraints. Maintaining these differences inside the same repo increases complexity.<br><br><b><u>The site will live on its own subdomain</u></b><br>A unique domain often signals a standalone identity and may benefit from an independent codebase.<br><br><b><u>The supported business area has significantly different needs</u></b><br>If the parent repository would require frequent coordination, approvals, or workarounds to support this business area, separation may improve execution speed.<br><br><b><u>The initiative follows a different pace and focus</u></b><br>Projects with rapid iteration, experimentation, or tight timelines are often slowed by shared release cycles and competing priorities.<br><br><b><u>There is a dedicated or separate product management team </u></b><br>Distinct product ownership typically implies separate planning, prioritization, and lifecycle management.<br><br><b><u>There is potential for priority conflicts with the parent site</u></b><br>If shared backlogs or pipelines create friction between unrelated goals, a separate repository can reduce conflict.<br><br><b><u>The site requires unique permission, authorization models or technical constraints </u></b><br>Significantly different access control, roles, or security requirements are strong signals for separation.<br>


<h2><b>4. When Not to Create a New Repository</b></h2>
A new repository is generally <b>not recommended</b> when:<br><br><ul><li>The site closely aligns with existing design, architecture, and business logic</li><li>The scope is small, incremental, or short-lived</li><li>The site depends heavily on shared runtime behaviour</li><li>There is no separate product ownership or roadmap</li><li>The long-term maintenance cost outweighs short-term convenience</li><li>There is no additional engineering capacity to support ownership</li><li>Site does not require any new (non-generic) blocks, apart of the blocks provided within milo core</li></ul><br>In these cases, extending an existing repository is usually the lower-risk option.<br>


<h2><b>5. Additional Considerations</b></h2>
The following factors should inform the decision but are not primary criteria:<br><br><ul><li>High engineering maintenance </li><li>Developer experience, including tooling, CI/CD, testing, and automation</li><li>Team skill sets and operational readiness</li><li>Long-term platform and architecture direction</li><li>Differences in release cadence</li><li>Dependency on shared services such as authentication, APIs, or design systems</li><li>SEO implications of shared versus separate domains</li>
<li>DA / Edge Delivery structural constraint: There is a strict contract between GitHub, DA, and Edge Delivery that requires a 1:1 mapping of <code>{org}/{site}</code>. Unlike SharePoint, nested subfolders cannot represent independent sites. Structures such as <code>{org}/{site}/{subsite}</code> are unsupported and may break. If multiple independent sites or domains are required, each must be created as its own top-level <code>{org}/{site}</code> entry (e.g., <code>{org}/site-a</code>, <code>{org}/site-b</code>).</li>
</ul>


<h2><b>6. Examples &amp; Case Studies</b></h2><b>New repository example</b><br><a href="https://github.com/adobecom/dme-partners">The DME Partners</a> site is an example for a standalone repository. While it wants to use shared Milo blocks such as global navigation, footer, and FEDS, it also introduces substantial custom gating logic and project-specific requirements. Keeping this work in the parent repo would increase coupling and complexity, while a separate repo allows independence without blocking shared development.<br><br><b>Repoless approach (only within adobecom org)</b><br>When a project primarily needs its own content space but does not require custom blocks or core code changes, a full standalone repository may be unnecessary. In these cases, a <a href="https://www.aem.live/docs/repoless"><i>repoless</i></a> setup can be used. This creates a new repository location that contains only the shared Milo code, enabling independent content ownership while avoiding code duplication and additional maintenance.
<br>


<h2><b>7. Recommendation Checklist</b></h2><br>

<table>
  <thead>
    <tr>
      <th>Question</th>
      <th>Yes/No</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Does it span multiple products?</td>
      <td></td>
    </tr>
    <tr>
      <td>Is the design substantially different?</td>
      <td></td>
    </tr>
    <tr>
      <td>Will it have its own subdomain?</td>
      <td></td>
    </tr>
    <tr>
      <td>Does the business operate differently from the parent site?</td>
      <td></td>
    </tr>
    <tr>
      <td>Is high pace or independence required?</td>
      <td></td>
    </tr>
    <tr>
      <td>Is there a dedicated PM team?</td>
      <td></td>
    </tr>
    <tr>
      <td>Are there potential priority conflicts?</td>
      <td></td>
    </tr>
  </tbody>
</table>

<b>If 2 or more are answered “Yes,” a standalone repo is recommended.</b>
<br>


<h2><b>8. Approval Process</b></h2>The decision should be made based on the Section 3 criteria, with alignment between Engineering and GWP.<br>The Milo Core team can be consulted to support the decision-making process.<br>The required documentation will consist in minimum 2 criteria from Section 3 along with a short written description of your use-case.<br>An architecture review is required if the change has high impact or cross-platform implications.<br>
<h2><b>9. Requesting a new repo after approval</b></h2>
Reach out to <a data-stringify-type="mention" data-stringify-label="@milo-eng" data-stringify-id="S03RLHRPG4X" href='https://adobe.enterprise.slack.com/admin/user_groups'>@milo-eng</a> with the appropriate documentation of approvals and use-case, after it has been decided that a standalone project needs to be created.<br>