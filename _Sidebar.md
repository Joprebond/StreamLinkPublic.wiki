<!--
  Custom wiki sidebar.
  GitHub wikis can't run JS/CSS, but <details>/<summary> is allowed by
  GitHub's HTML sanitizer and browsers render it as a native collapsible
  section (closed by default, click the triangle/summary line to expand).

  HOW TO ADD A SECTION
  ---------------------
  <details>
  <summary>Section Title</summary>

  - [[Page Title|Page-File-Name]]
  - [[Another Page|Another-Page-File-Name]]

  </details>

  Notes:
  - Leave a blank line after <summary> and before </details> — without it
    GitHub sometimes fails to render the Markdown list inside as a list.
  - [[Text|Page-File-Name]] is the wiki link shorthand; Page-File-Name must
    match the .md filename (minus extension) exactly.
  - Add "open" to start a section expanded: <details open>
  - Nest another <details> block inside one for sub-sections.
-->

[[Home]]

[[Getting Started|Getting-Started]]

<details open>
<summary>Major Topics</summary>

- [[Event Configs|Event-Configs]]
- [[Conditions|Conditions]]
- [[Action Items|Action-Items]]
- [[Variables|Variables]]

</details>

<details>
<summary>Providers</summary>

- [[Provider Variable Mapping|Provider-Variable-Mapping]]
- [[Twitch|Provider-Twitch]]
- [[Stream Link|Provider-Stream-Link]]

</details>

<details>
<summary>Type / Enum Reference</summary>

- [[Event Config Enums|Event-Config-Enums]]
- [[Condition Enums|Condition-Enums]]
- [[Action Item Enums|Action-Item-Enums]]

</details>

<!--
  EXAMPLE: nested sub-section
  <details>
  <summary>Parent Section</summary>

  - [[Some Page|Some-Page]]

  <details>
  <summary>Nested Sub-section</summary>

  - [[Child Page|Child-Page]]

  </details>

  </details>
-->
