
# Documented

Not necessarily things you’ll use. But caught your interest enough to save.

## Checklists

### Checkboxes - Priority checkboxes
- **author**: rushi
- **source**: [This git collection](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Checkboxes%20-%20Priority%20checkboxes.md)
![[Obsidian - CSS Snippets.png]]
- ! I tried it on the wizarducks vault and it didn’t work, not sure why.
- $ Highly customizeable code.

#### Code:

Note that you can just copy paste this and add as many colors and tags you want.

```css
.HyperMD-list-line:has(.cm-tag-p1) .task-list-label {
  --checkbox-border-color: red;
}
.task-list-item:has([href="#p1"]) {
  --checkbox-border-color: red;
}

.HyperMD-list-line:has(.cm-tag-p2) .task-list-label {
  --checkbox-border-color: gold;
}
.task-list-item:has([href="#p2"]) {
  --checkbox-border-color: gold;
}

.HyperMD-list-line:has(.cm-tag-p3) .task-list-label {
  --checkbox-border-color: #1895f5;
}
.task-list-item:has([href="#p3"]) {
  --checkbox-border-color: #1895f5;
}
```

---
#### How to use

```markdown
- [ ] High priority #p1
- [ ] Medium priority #p2
- [ ] Low priority #p3

```




### Tags styling - Target specific tag

- **author**: rushi
- **source**: [Git](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Tags%20styling%20-%20Target%20specific%20tag.md)

![[2025-07-17 - Callout inside others.png]]

- ! You have to manually set up tags like I did.
- $ It combos REALLY well with notes
- ! If you like to not use tags for that, you need to tweak for another kind of content
- $ If you do use tags for this, it uses search REALLY well as a pseudo-kanban
###### Tweaking Notes

 1. Remember you can ~={green}tweak borders.=~
 2. This css specifically tries to go for links here.
    
     Due to the nature of tags. But `^=` selector is “starts with”. 
     
     You can probably make metadata for pseudo-tags with `has` property if it is inside another div of kind.  

#### Code:

```css
/* Tags styling - Target specific tag */
.tag[href^="#obsidian"] {
  background-color: rgb(var(--color-obsidian-rgb), 0.1);
  color: var(--obsidian);
  font-weight: bolder;
}

/* Feel free to customize for other tags by modifying the selector and color variables below */

body {
  --color-obsidian-rgb: 233, 49, 71;
  --obsidian: rgb(var(--color-obsidian-rgb));
}
```

#### Tweaked Code

This is the current code on the vault for comboing with [[#Checkboxes - Priority checkboxes]].

```css
/* Tags styling - Target specific tag */
.tag[href^="#p1"] {
  background-color: rgb(var(--color-obsidian-rgb), 0.1);
  color: red;
  font-weight: bolder;
}

/* Tags styling - Target specific tag */
.tag[href^="#p2"] {
  background-color:rgba(255, 215, 0, 0.1);
  color: gold;
  font-weight: bolder;
}

.tag[href^="#p3"] {
  background-color: rgba(24, 149, 245, 0.1);
  color: #1895f5;
  font-weight: bolder;
}

/* Feel free to customize for other tags by modifying the selector and color variables below */

body {
  --color-obsidian-rgb: 233, 49, 71;
  --obsidian: rgb(var(--color-obsidian-rgb));
}

```
---
#### How to use

```markdown
#use_the_tag
```

## Callouts

### Label callout

- **author**: sailKite, Lunairee
- **source**: [This git](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Callout%20styling%20-%20Label%20callout.md#callout-styling---label-callout), [apparently this thread inside Discord](https://discord.com/channels/686053708261228577/702656734631821413/1073456247849881610)

![[Obsidian - CSS Snippets - Label Callout.png]]


- ! Regular colors from callouts can come bit too strong. 
- $ Positives It is a great divider on its own.
- $ Customizing it seems like a good idea.
- $ Plugin Callout Menu Is a good combo.

#### Code:

```css
/* original by Lunairee#2396 on Obsidian Discord */
.callout[data-callout-metadata*="label"] {
  --block-spacing: 1rem;
  --speaker-block-width: 20%;
  margin: 0px;
  padding: 0px;
  display: grid;
  grid-template-columns: var(--speaker-block-width) calc(100% - var(--speaker-block-width));
  background-color: var(--background-primary);
  border: none;
}

.callout[data-callout-metadata*="label"] .callout-title {
  display: inline-block;
  height: calc(100% - var(--block-spacing));
  text-align: right;
  border-right: 3px solid;
  padding-right: var(--block-spacing);
  flex: 1 0 auto;
}

.callout[data-callout-metadata*="label"] > * {
  margin-top: var(--block-spacing);
}

.callout[data-callout-metadata*="label"] > .callout-title > .callout-icon {
  display: none;
}

.callout[data-callout-metadata*="label"] > .callout-content {
  padding: 0px var(--block-spacing);
}
.callout[data-callout-metadata*="label"] > .callout-content > p:first-child {
  margin-top: 0px;
}
.callout[data-callout-metadata*="label"] > .callout-content > p:last-child {
  margin-bottom: 0px;
}

```

---
#### How to use

```markdown
> [!bug|label] Your title here
> You can use any callout, the metadata comes from "label"
```



### Infobox (Wiki callout)

- **author**: chuckharmston
- **source**: [Found here](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Callout%20styling%20-%20Wikipedia%20like%20infobox.md) but it is from [here](https://gist.github.com/chuckharmston/3ea52371c399377bad1e3adbe46024a9)

![[Obsidian - CSS Snippets - Wiki callout.png]]

- ! Downsides Formatting it is a bit of a bitch.
- ! Insert table didn’t quite work out of the box, but the css for it is decent
- $ Positives Decent with images
- $ Combos with the Fast Color Text Plugin.
- $ Accepts links quite well
- $ Even if uninstalled the CSS will have all data shown and let regular callout markdown take over.

#### Code:

```css
|   |
|---|
|/* @settings|

|   |
|---|
||

|   |
|---|
|name: Infobox|

|   |
|---|
|id: infobox|

|   |
|---|
|settings:|

|   |
|---|
|-|

|   |
|---|
|id: infobox-enabled|

|   |
|---|
|title: Enable Infobox|

|   |
|---|
|type: class-toggle|

|   |
|---|
|description: Enable infoboxes.|

|   |
|---|
|default: true|

|   |
|---|
|-|

|   |
|---|
|id: infobox-width|

|   |
|---|
|title: Width|

|   |
|---|
|description: Maximum width of the infobox, in pixels.|

|   |
|---|
|type: variable-number-slider|

|   |
|---|
|default: 256|

|   |
|---|
|min: 192|

|   |
|---|
|max: 384|

|   |
|---|
|step: 1|

|   |
|---|
|format: px|

|   |
|---|
|-|

|   |
|---|
|id: infobox-hide-thead|

|   |
|---|
|title: Hide table headers|

|   |
|---|
|type: class-toggle|

|   |
|---|
|description: Hides table header rows inside of infoboxes.|

|   |
|---|
|default: true|

|   |
|---|
|*/|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled,|

|   |
|---|
|body:not(.css-settings-manager) {|

|   |
|---|
|--infobox-font-size: var(--font-smaller);|

|   |
|---|
|--infobox-gap: 16px;|

|   |
|---|
|--infobox-width: 256px;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled .cm-sizer:has([data-callout="infobox"]),|

|   |
|---|
|body:not(.css-settings-manager) .cm-sizer:has([data-callout="infobox"]),|

|   |
|---|
|body.infobox-enabled .markdown-preview-sizer:has([data-callout="infobox"]),|

|   |
|---|
|body:not(.css-settings-manager) .markdown-preview-sizer:has([data-callout="infobox"]) {|

|   |
|---|
|--callout-padding: var(--size-4-2);|

|   |
|---|
|--file-line-width: calc(700px + var(--infobox-width));|

|   |
|---|
|--list-spacing: 0.125em;|

|   |
|---|
|--table-header-size: 1em;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled .cm-callout:has([data-callout="infobox"]) .edit-block-button,|

|   |
|---|
|body:not(.css-settings-manager) .cm-callout:has([data-callout="infobox"]) .edit-block-button {|

|   |
|---|
|display: none !important;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled [data-callout="infobox"],|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] {|

|   |
|---|
|background: transparent;|

|   |
|---|
|border: 1px solid var(--background-modifier-border);|

|   |
|---|
|font-size: var(--infobox-font-size);|

|   |
|---|
|margin: 0 auto;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-title,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-title {|

|   |
|---|
|display: none !important;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content {|

|   |
|---|
|background: transparent;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .edit-block-button,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .edit-block-button {|

|   |
|---|
|display: none;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content h2,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content h2 {|

|   |
|---|
|font-size: 1.25em;|

|   |
|---|
|margin: 0 0 var(--size-4-2);|

|   |
|---|
|text-align: center;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content h3,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content h3 {|

|   |
|---|
|background: var(--background-secondary);|

|   |
|---|
|font-size: 1.0625em;|

|   |
|---|
|margin: var(--size-4-1) 0 !important;|

|   |
|---|
|padding: var(--size-2-1) var(--size-2-2);|

|   |
|---|
|text-align: center;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content table,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content table,|

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content p,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content p,|

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content ol,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content ol,|

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content ul,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content ul {|

|   |
|---|
|margin: var(--size-4-2) 0;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content table,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content table {|

|   |
|---|
|width: 100%;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled.infobox-hide-thead [data-callout="infobox"] .callout-content thead,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content thead {|

|   |
|---|
|display: none;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content thead tr,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content thead tr {|

|   |
|---|
|border-bottom: 1px solid var(--background-modifier-border);|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content td,|

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content th,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content td,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content th {|

|   |
|---|
|border-width: 0 !important;|

|   |
|---|
|padding: var(--list-spacing) 0 var(--list-spacing) var(--callout-padding);|

|   |
|---|
|width: 65%;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content td:first-child,|

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content th:first-child,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content td:first-child,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content th:first-child {|

|   |
|---|
|font-weight: bold;|

|   |
|---|
|padding: 0;|

|   |
|---|
|text-align: right;|

|   |
|---|
|width: 35%;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content p,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content p {|

|   |
|---|
|text-align: center;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content li,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content li {|

|   |
|---|
|line-height: var(--line-height-tight);|

|   |
|---|
|}|

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content p:has(.internal-embed),|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content p:has(.internal-embed) {|

|   |
|---|
|margin: 0;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled [data-callout="infobox"] .callout-content .internal-embed,|

|   |
|---|
|body:not(.css-settings-manager) [data-callout="infobox"] .callout-content .internal-embed {|

|   |
|---|
|border-radius: 0;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled:not(.is-mobile) .markdown-preview-sizer:has([data-callout="infobox"]),|

|   |
|---|
|body.infobox-enabled.is-tablet .markdown-preview-sizer:has([data-callout="infobox"]),|

|   |
|---|
|body:not(.css-settings-manager):not(.is-mobile) .markdown-preview-sizer:has([data-callout="infobox"]),|

|   |
|---|
|body:not(.css-settings-manager).is-tablet .markdown-preview-sizer:has([data-callout="infobox"]),|

|   |
|---|
|body.infobox-enabled:not(.is-mobile) .cm-contentContainer:has([data-callout="infobox"]) .cm-content,|

|   |
|---|
|body.infobox-enabled.is-tablet .cm-contentContainer:has([data-callout="infobox"]) .cm-content,|

|   |
|---|
|body:not(.css-settings-manager):not(.is-mobile) .cm-contentContainer:has([data-callout="infobox"]) .cm-content,|

|   |
|---|
|body:not(.css-settings-manager).is-tablet .cm-contentContainer:has([data-callout="infobox"]) .cm-content {|

|   |
|---|
|position: relative;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled:not(.is-mobile) .cm-contentContainer:has([data-callout="infobox"]) .cm-content,|

|   |
|---|
|body.infobox-enabled.is-tablet .cm-contentContainer:has([data-callout="infobox"]) .cm-content,|

|   |
|---|
|body:not(.css-settings-manager):not(.is-mobile) .cm-contentContainer:has([data-callout="infobox"]) .cm-content,|

|   |
|---|
|body:not(.css-settings-manager).is-tablet .cm-contentContainer:has([data-callout="infobox"]) .cm-content,|

|   |
|---|
|body.infobox-enabled:not(.is-mobile) .cm-contentContainer:has([data-callout="infobox"]) + .embedded-backlinks,|

|   |
|---|
|body.infobox-enabled.is-tablet .cm-contentContainer:has([data-callout="infobox"]) + .embedded-backlinks,|

|   |
|---|
|body:not(.css-settings-manager):not(.is-mobile) .cm-contentContainer:has([data-callout="infobox"]) + .embedded-backlinks,|

|   |
|---|
|body:not(.css-settings-manager).is-tablet .cm-contentContainer:has([data-callout="infobox"]) + .embedded-backlinks,|

|   |
|---|
|body.infobox-enabled:not(.is-mobile) .markdown-preview-sizer:has([data-callout="infobox"]) > div:not(.mod-header),|

|   |
|---|
|body.infobox-enabled.is-tablet .markdown-preview-sizer:has([data-callout="infobox"]) > div:not(.mod-header),|

|   |
|---|
|body:not(.css-settings-manager):not(.is-mobile) .markdown-preview-sizer:has([data-callout="infobox"]) > div:not(.mod-header),|

|   |
|---|
|body:not(.css-settings-manager).is-tablet .markdown-preview-sizer:has([data-callout="infobox"]) > div:not(.mod-header) {|

|   |
|---|
|margin-right: calc(var(--infobox-width) + var(--infobox-gap));|

|   |
|---|
|position: relative;|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled:not(.is-mobile) .cm-callout:has([data-callout="infobox"]),|

|   |
|---|
|body.infobox-enabled.is-tablet .cm-callout:has([data-callout="infobox"]),|

|   |
|---|
|body:not(.css-settings-manager):not(.is-mobile) .cm-callout:has([data-callout="infobox"]),|

|   |
|---|
|body:not(.css-settings-manager).is-tablet .cm-callout:has([data-callout="infobox"]),|

|   |
|---|
|body.infobox-enabled:not(.is-mobile) .markdown-preview-sizer > div:has([data-callout="infobox"]),|

|   |
|---|
|body.infobox-enabled.is-tablet .markdown-preview-sizer > div:has([data-callout="infobox"]),|

|   |
|---|
|body:not(.css-settings-manager):not(.is-mobile) .markdown-preview-sizer > div:has([data-callout="infobox"]),|

|   |
|---|
|body:not(.css-settings-manager).is-tablet .markdown-preview-sizer > div:has([data-callout="infobox"]) {|

|   |
|---|
|margin-bottom: var(--file-margins);|

|   |
|---|
|position: absolute !important;|

|   |
|---|
|right: calc(-1 * (var(--infobox-width) + var(--infobox-gap)));|

|   |
|---|
|top: 0;|

|   |
|---|
|width: var(--infobox-width);|

|   |
|---|
|}|

|   |
|---|
||

|   |
|---|
|body.infobox-enabled:not(.is-mobile) .show-inline-title .markdown-preview-sizer > div:has([data-callout="infobox"]),|

|   |
|---|
|body.infobox-enabled.is-tablet .show-inline-title .markdown-preview-sizer > div:has([data-callout="infobox"]),|

|   |
|---|
|body:not(.css-settings-manager):not(.is-mobile) .show-inline-title .markdown-preview-sizer > div:has([data-callout="infobox"]),|

|   |
|---|
|body:not(.css-settings-manager).is-tablet .show-inline-title .markdown-preview-sizer > div:has([data-callout="infobox"]) {|

|   |
|---|
|top: calc(var(--inline-title-size) * var(--inline-title-line-height) + 0.5em);|

}
```

---
#### How to use

```markdown
> [!infobox]
>
> ## Dansby Swanson
>
> ![[dansby-swanson.jpeg]]
> Dansby Swanson details decision to sign with the Chicago Cubs
>
> ### Chicago Cubs – No. 7
>
> | Type     | Stat                                          |
> | -------- | --------------------------------------------- |
> | Position | Shortstop                                     |
> | Born     | February 11, 1994 (age 28), Kennesaw, Georgia |
> | Bats     | Right                                         |
> | Throws   | Right                                         |
>
> ### MLB debut
>
> August 17, 2016, for the Atlanta Braves
>
> ### MLB statistics
>
> | Type | Stat |
> | ---- | ---- |
> | AVG  | .256 |
> | HR   | 103  |
> | RBI  | 413  |
>
> ### Teams
>
> - Atlanta Braves (2016-2022)
> - Chicago Cubs (2023-)
>
> ### Career highlights and awards
>
> - All-Star (2022)
> - World Series champion (2021)
> - Gold Glove Award (2022)
```



### Multi Column Callout

- **author**: Faiz Khuzaimah
- **source**: [Github](https://github.com/efemkay/obsidian-modular-css-layout?tab=readme-ov-file)
- **Style Settings**: Yes


![[Obsidian - CSS Snippets Multi Column.png]]

- ! Code is too big to do simple tweaks and edits
- $ It works and has simple syntax on the markdown side.

#### Code:
It is *humoungous*, just keeping it here for preservation sake
###### Too big not to hide it
```css
/* === README ===
	Snippet: MCL Multi Column / Author: Faiz Khuzaimah / twitter: @faizkhuzaimah / github: https://github.com/efemkay

	Ver 0.10.0 (updated 2024-09-01)
	- introduce fw dw and pw
	- added left-right margin for Float Callout
	- refactor List Column code to improve performance
	Ver 0.9.10 (updated 2024-06-26)
	- fix issues #81 and #89
	Ver 0.9.9 (updated 2024-01-25)
	- code cleanup (including -small -medium -large)
	- improve css performance on float but require cssclass use again
	Ver 0.9.8 (updated 2023-11-03)
	- fixes on sub-callout becomes flexible height (and introduce option for such)
	Ver 0.9.7 (updated 2023-10-13)
	- GH FR issue #41, #42 and fixed GH issue #35. MC Callout now supports sub-blockquote and sub-paragraph
	- GH FR issue #43. MC Callout now supports Multi Column within Multi Column
	Ver 0.9.5 (updated 2023-07-30)
	- fixes on minimal float affecting Minimal own wide table feature
	- fixes on properties padding affecting Minimal
	Ver 0.9.4 (updated 2023-07-06)
	- improved MC Callout compatibility with Minimal theme V7.0
	- improved MC Callout compatibility with Blue Topaz
	Ver 0.9.3 (updated 2023-06-24)
	- add support for List Column for li that's also a header
	- fixes on column ruler to apply properly only for List Column on first ul only
	- fixes on Float Callout in LP not floating due to additional div layer
	Ver 0.9.2 (updated 2023-05-27)
	- fix MC List Card mistakenly affect non List Card bullet list padding in same note
	- fix obsidian default bullet "draw" not rendered properly in List Column (for the ones using tag and contextual typography plugin)
	Ver 0.9.1 (updated 2023-04-06)
	- fix MC "fixed center" option not properly coded
	- fix MC List Grid previous not support sublist
	- fix MC List Column margin top for first column
	- fix MC List Grid for first bullet header
	Ver 0.9.0 (updated 2023-04-01)
	- MC - add option to hide SNW block ref for images in MC Callout
	- MC - added wide option for List Grid/Card
	- MC - added option to adjust float callout top margin
	- MC - added fixed width option
	- fix support minimal Callout style Outlined
	- List Column/Grid/Card fully support :has()

	What is this snippet for?
	- to allow Obsidian users to change the layout with preset css by just specifying
	  the cssClass in the frontmatter (YAML) or naming the Callout block
	- available cssClass
		- cssClass: two-column-list
		- cssClass: {.two-column-list-block}
		- cssClass: three-column-list
		- cssClass: {.three-column-list-block}
		- cssClass: multi-column-list
	- available Callout format
		- [!multi-column]
		- [!blank] / [!blank-container]

	Compatibility
	- tested to work fine with the following Community Theme
		- Default Theme
		- Big Sur / Blue Topaz / California Cost / Notation / Pisum / Prism / Things / Typewriter (with minor issue on title color)
	- known to be not working
		- Primary (due to the theme heaving theming, box-shadow and so on)

	Credits
	- Kevin Powell Youtube channel
	- https://css-tricks.com/
	- discord OMG members @Cáo thoát tục (Cáo thoát tục#6993), @mulfok (mulfok#6931) and @Rainbell (Rainbell#3617)
	- kepano for accomodating my snippets adjustment
	- trainbuffer for numerous help and assisted css snippets
*/



body{
	/* for list column, grid and card */
	--list-min-width: 200px;
	--col-rule-color: var(--background-modifier-border); /* #b3b3b3; */
	--col-rule-width: 1px;
	--list-grid-min-width: 250px;
	--list-grid-wide-min-width: 350px;

}
.theme-dark {
/*	--background-mcl-card: hsl(300, 5%, 15%); */
}
.theme-light {
/*	--background-mcl-card: hsl(300, 5%, 90%); */
}


/* === General === */

	/* -- Fixed Width definition -- */
	/* quadruple the last .callout to win specificity with main multi-column callout */
	div[data-callout-metadata*="fw"].callout.callout.callout { flex-grow: 0; flex-shrink: 0;}
	div[data-callout-metadata*="fw1"].callout.callout.callout.callout { flex-basis: 100px; width: 100px; }
	div[data-callout-metadata*="fw2"].callout.callout.callout.callout { flex-basis: 200px; width: 200px; }
	div[data-callout-metadata*="fw3"].callout.callout.callout.callout { flex-basis: 300px; width: 300px; }
	div[data-callout-metadata*="fw4"].callout.callout.callout.callout { flex-basis: 400px; width: 400px; }
	div[data-callout-metadata*="fw5"].callout.callout.callout.callout { flex-basis: 500px; width: 500px; }
	div[data-callout-metadata*="fw6"].callout.callout.callout.callout { flex-basis: 600px; width: 600px; }
	div[data-callout-metadata*="fw7"].callout.callout.callout.callout { flex-basis: 700px; width: 700px; }
	div[data-callout-metadata*="fw8"].callout.callout.callout.callout { flex-basis: 800px; width: 800px; }
	div[data-callout-metadata*="fw9"].callout.callout.callout.callout { flex-basis: 900px; width: 900px; }

	div[data-callout-metadata*="pw1"].callout.callout.callout.callout { flex-basis: 10%; width: 10%; }
	div[data-callout-metadata*="pw2"].callout.callout.callout.callout { flex-basis: 18%; width: 18%; }
	div[data-callout-metadata*="pw3"].callout.callout.callout.callout { flex-basis: 28%; width: 28%; }
	div[data-callout-metadata*="pw4"].callout.callout.callout.callout { flex-basis: 38%; width: 38%; }
	div[data-callout-metadata*="pw5"].callout.callout.callout.callout { flex-basis: 48%; width: 48%; }
	div[data-callout-metadata*="pw6"].callout.callout.callout.callout { flex-basis: 58%; width: 58%; }
	div[data-callout-metadata*="pw7"].callout.callout.callout.callout { flex-basis: 68%; width: 68%; }
	div[data-callout-metadata*="pw8"].callout.callout.callout.callout { flex-basis: 78%; width: 78%; }
	div[data-callout-metadata*="pw9"].callout.callout.callout.callout { flex-basis: 88%; width: 88%; }


	/* metadata "wide-x" to control subcallout flexible max width. only discrete 2,4,8,16 */
	div[data-callout="multi-column"].callout > .callout-content > div[data-callout-metadata*="mw0"].callout.callout { flex-basis: 0; }
	div[data-callout="multi-column"].callout > .callout-content > div[data-callout-metadata*="dw1"].callout { flex: 1 0 auto; }
	div[data-callout="multi-column"].callout > .callout-content > div[data-callout-metadata*="dw2"].callout { flex: 2 0 auto; }
	div[data-callout="multi-column"].callout > .callout-content > div[data-callout-metadata*="dw3"].callout { flex: 3 0 auto; }
	div[data-callout="multi-column"].callout > .callout-content > div[data-callout-metadata*="dw4"].callout { flex: 4 0 auto; }
	div[data-callout="multi-column"].callout > .callout-content > div[data-callout-metadata*="dw5"].callout { flex: 5 0 auto; }
	div[data-callout="multi-column"].callout > .callout-content > div[data-callout-metadata*="dw6"].callout { flex: 6 0 auto; }
	div[data-callout="multi-column"].callout > .callout-content > div[data-callout-metadata*="dw7"].callout { flex: 7 0 auto; }
	div[data-callout="multi-column"].callout > .callout-content > div[data-callout-metadata*="dw8"].callout { flex: 8 0 auto; }
	div[data-callout="multi-column"].callout > .callout-content > div[data-callout-metadata*="dw9"].callout { flex: 9 0 auto; }




/* === Multi Column Callout (MCC) === */
	/* 	some issues still persists
		(2) some theme uses transparency to affect .callout-title */

	/* common MCC variables */
	body {
		--mcc-img-snw-display: none;
		--callout-min-width: 200px;
		--callout-nowrap-min-width: 250px;
		--callout-gap: 1em;
		--callout-margin: 0px;
	}
	[data-callout="multi-column"].callout {
		--callout-blend-mode: normal;
	}

	/* -- Main MCC Code -- */

		/* remove callout-title and make callout-content as part of main callout for box formatting */
		div[data-callout="multi-column"].callout > .callout-title { display: none; }
		div[data-callout="multi-column"].callout > .callout-content { display: contents; }
		/* make the main callout a flex and remove box formatting */
		/* --columns: unset to undo Sanctum's mod */
		div[data-callout="multi-column"].callout
			{ display: flex; flex-wrap: wrap; gap: var(--callout-gap); background: unset; border: unset; margin: unset; padding: unset; clear: both; --columns: unset; }
		/* make the subcallout in flex column to allow growing vertically */
		div[data-callout="multi-column"].callout .callout:not([data-callout="multi-column"]) { display: flex; flex-direction: column; }
		div[data-callout="multi-column"].callout:not(.is-collapsed) .callout { margin-inline: var(--callout-margin); margin-block: var(--callout-margin); } /* to allow spacing for box shadow */
		div[data-callout="multi-column"].callout .callout .callout-content { flex-grow: 1}

		div[data-callout="multi-column"].callout > .callout-content > *:is(div,ul,blockquote,p) { flex: 1 1 var(--callout-min-width); margin: 0;}

		/* metadata "wide-x" to control subcallout flexible max width. only discrete 2,4,8,16 */
		div[data-callout="multi-column"].callout > .callout-content > div[data-callout-metadata*="min-0"] { flex-basis: 0; }
		div[data-callout="multi-column"].callout > .callout-content > div[data-callout-metadata*="wide-2"] { flex-grow: 2; }
		div[data-callout="multi-column"].callout > .callout-content > div[data-callout-metadata*="wide-3"] { flex-grow: 3; }
		div[data-callout="multi-column"].callout > .callout-content > div[data-callout-metadata*="wide-4"] { flex-grow: 4; }
		div[data-callout="multi-column"].callout > .callout-content > div[data-callout-metadata*="wide-5"] { flex-grow: 5; }

		@media (min-width: 500px) {
			/* .is-collapsed is used to draw the border-left only when it's collapsed */
			div[data-callout="multi-column"].callout > div.callout-content .callout.is-collapsed { box-shadow: unset; height: min-content;}
		}

	/* -- MCC Variant - Flexible Height for Subcallout / Children -- */
		/* also useful if one wants to have non callout children like table and don't want to fill the height */
		div[data-callout="multi-column"].callout {}
		div[data-callout="multi-column"][data-callout-metadata*="flex-h"].callout { align-items: flex-start; }

	/* -- MCC Variation - Fixed Columns -- */
		div[data-callout="multi-column"][data-callout-metadata*="col3"]:not([data-callout-metadata*="icons"]).callout {
			display: grid;
			grid-template-columns: 1fr 1fr 1fr;
		}

	/* -- MCC Variation - Icons -- */

		/* Main code */
		div[data-callout="multi-column"][data-callout-metadata*="icons"] {

			&.callout { justify-content: center; }
			&.callout .callout { display: flex; flex-direction: row; flex-wrap: wrap; }
			&.callout.callout .callout-content > p { flex-grow: 1; text-align: center; }
			/* Options for number of columns */
			&[data-callout-metadata*="col2"].callout.callout .callout-content > p { flex-basis: 40%; }
			&[data-callout-metadata*="col3"].callout.callout .callout-content > p { flex-basis: 30%; }
			&[data-callout-metadata*="col4"].callout.callout .callout-content > p { flex-basis: 22%; }
			&[data-callout-metadata*="col5"].callout.callout .callout-content > p { flex-basis: 18%; }

			/* listive theme */
			&.callout p:first-child { margin-top: revert; }
		}


	/* -- MCC Variation - Fixed Width Option -- */
		/* Fixed Width Option (using callout-metadata) */
		div[data-callout="multi-column"][data-callout-metadata*="center-fixed"].callout { justify-content: center; }
		div[data-callout="multi-column"][data-callout-metadata*="left-fixed"].callout { justify-content: flex-start; }
		div[data-callout="multi-column"][data-callout-metadata*="right-fixed"].callout { justify-content: flex-end; }
		div[data-callout="multi-column"][data-callout-metadata*="fixed"].callout > .callout-content > *:is(div,ul) { flex-grow: 0; }

		/* Callout size for Fixed Width Option */
		div[data-callout="multi-column"][data-callout-metadata*="fixed"][data-callout-metadata*="small"].callout > .callout-content > *:is(div,ul) { flex-basis: calc( var(--float-small-width) * 0.5 ); }
		div[data-callout="multi-column"][data-callout-metadata*="fixed"][data-callout-metadata*="medium"].callout > .callout-content > *:is(div,ul) { flex-basis: calc( var(--float-medium-width) * 0.65); }
		div[data-callout="multi-column"][data-callout-metadata*="fixed"][data-callout-metadata*="large"].callout > .callout-content > *:is(div,ul) { flex-basis: calc( var(--float-large-width) * 0.8); }


	/* -- MCC Variation - No Wrap Option -- */

		/* No-Wrap Option (using callout-metadata) - for single row with horizontal scrollbar */
		div[data-callout="multi-column"][data-callout-metadata*="no-wrap"].callout {
			flex-wrap: nowrap; overflow-x: scroll;
			& > .callout-content > *:is(div,ul) { flex-shrink: 0; }
		}

		/* No-Wrap Option, Width Options. Legacy width option. better to dw, pw and fw options at the top */
		.callout[data-callout="multi-column"][data-callout-metadata*="no-wrap"] .callout[data-callout-metadata*="small"] { flex-basis: 300px; }
		.callout[data-callout="multi-column"][data-callout-metadata*="no-wrap"] .callout[data-callout-metadata*="medium"] { flex-basis: 400px; }
		.callout[data-callout="multi-column"][data-callout-metadata*="no-wrap"] .callout[data-callout-metadata*="large"] { flex-basis: 600px; }

		/* Align center for items in callout */
		div[data-callout="multi-column"] .callout[data-callout-metadata*="center"] { text-align: center; }


	/* -- Special Adjustment for Community Themes -- */

		 /* Special Adjustment -- for theme with negative margin & box shadow. (e.g. Prism) */
		div[data-callout="multi-column"].callout > .callout-content { margin-top: unset;}
		div[data-callout="multi-column"].callout:not(.is-collapsed) { box-shadow: unset;}

		/* Blue Topaz - remove box shadow from main [!multi-column] */
		body[class*="notebook-liked-markdown-page"].shade-callout-style .callout[data-callout="multi-column"] { box-shadow: unset !important; }

		/* Special Adjustment -- for minimal left margin *//*
		.markdown-source-view.mod-cm6.is-readable-line-width .cm-embed-block.cm-callout > div[data-callout="multi-column"].callout
			{ width: 100%; max-width: 100%; margin-inline: 0 !important; }

		/* Minimal -  .dataview.list-view-ul width - Minimal set the width with --line-width-adaptive (40rem by default) */
		body:not(.table-100):not(.table-max):not(.table-wide) .markdown-preview-view.is-readable-line-width:not(.table-100):not(.table-max):not(.table-wide) div[data-callout="multi-column"].callout .dataview.list-view-ul {width: auto;}

		/* Minimal -- Callout Outline, to ensure sub-callout not overlapped and hidden */
		.callouts-outlined div[data-callout="multi-column"].callout:not(.is-collapsed) .callout:not([data-callout="multi-column"]) {
			margin-top: 1em;
		}


	/* -- Special Adjustment for Plugins / Markdown Elements -- */

		/* SNW plugin */
		div[data-callout*="multi-column"].callout .callout-content span.image-embed + .snw-reference { display: var(--mcc-img-snw-display); }




/* === Blank Container "DIV"'s - can be used with Main Multi-Column layout above === */

	/* "blank-container" - no bg, no border, no title, no nothing, and remove the ligthen effect */
	div[data-callout*="blank"].callout {--callout-blend-mode: normal;}
	div[data-callout*="blank"].callout > .callout-title { display: none; }
	div[data-callout*="blank"].callout > .callout-content {display: contents;}
	div[data-callout*="blank"].callout { border: 0; padding-top: 0; padding-inline: 5px; background: unset; box-shadow: unset; }

	/* -- No Margin -- */
	/* issues still persists
	   - headers font size not same
	   - "no-margin" not fully workable in editing view due to wide-page override for Minimal theme
	*/
	div[data-callout-metadata*="no-margin"]:is(.cm-callout, .callout.callout, .callout.callout .callout-content) {margin: 0; padding: 0;}

	/* -- No Margin for only child -- */
		div[data-callout*="blank"].callout .callout-content > p:only-child {
			margin-block: 0;
		}


	/* -- Special Adjustment for Themes -- */

		/* Mado. Remove  theme's pseudo left border */
		div[data-callout*="blank"] .callout-content::before { display: none; }


/* === Text Justify === */

	.text-justify :is(.markdown-preview-view p,.markdown-source-view .cm-line) { text-align: justify; }


/* === Floating Callout - Base === */
	/* float uses callout-metadata to control the layout. can apply to any callout */

	/* variables */
	body {
		--float-small-width: 300px;
		--float-medium-width: 400px;
		--float-large-width: 600px;

		--float-left-callout-margin: 0 15px 0 0;
		--float-right-callout-margin: 0 0 0 15px;
		--float-callout-top-margin: 0em;
		--float-callout-bottom-margin: 0em;
		--float-callout-snw-display: none;
	}
	/* variables */
	body {
		--float-left-callout-margin-inline: 0 12px;
		--float-right-callout-margin-inline: 12px 0;
		--float-snw-display: none;
	}


	/* -- Main Code. Use media query so that floats only works when there's enough width */
	@media (min-width: 500px){
		.markdown-source-view .cm-embed-block.cm-callout:has(> div.markdown-rendered > [data-callout-metadata*="float-left"]) { display: inline; z-index: 30;}
		.markdown-source-view .cm-embed-block.cm-callout:has(> div.markdown-rendered > [data-callout-metadata*="float-left"]) > div > .callout { float: left; z-index: 30; }
		.markdown-source-view .cm-embed-block.cm-callout:has(> div.markdown-rendered > [data-callout-metadata*="float-left"]) > .edit-block-button { display: none; }
		.markdown-reading-view div[data-callout-metadata*="left"].callout {float: left;}

		.markdown-source-view .cm-embed-block.cm-callout:has(> div.markdown-rendered > [data-callout-metadata*="float-right"]) { display: inline; z-index: 30;}
		.markdown-source-view .cm-embed-block.cm-callout:has(> div.markdown-rendered > [data-callout-metadata*="float-right"]) > div > .callout { float: right; z-index: 30; }
		.markdown-source-view .cm-embed-block.cm-callout:has(> div.markdown-rendered > [data-callout-metadata*="float-right"]) > .edit-block-button { display: none; }
		.markdown-reading-view div[data-callout-metadata*="right"].callout {float: right; }

		.markdown-source-view.mod-cm6 .cm-embed-block.cm-callout :is(.callout[data-callout-metadata*="left"], .callout[data-callout-metadata*="right"]) .callout-content > p:last-of-type { margin-bottom: auto;}

		[data-callout-metadata*="float-right"].cm-embed-block.cm-callout {width: auto !important;}

		/* remove margin from first para in the float callout */
		.callout:is(div[data-callout-metadata*="left"],div[data-callout-metadata*="right"]) .callout-content > :is(p:first-child,ul:first-child,ol:first-child) {margin-top: 0;}

		/* Adjustable Gap */
		/* 26Mar2023 only top for now, to work on left-right later */
		.markdown-source-view.mod-cm6 .callout:is(div[data-callout-metadata*="left"]),
		.markdown-source-view.mod-cm6 .callout:is(div[data-callout-metadata*="right"])
			{ margin-top: calc(1em * var(--line-height-normal) + var(--float-callout-top-margin)); }

		/**/
		.markdown-source-view.mod-cm6 .callout:is(div[data-callout-metadata*="left"]),
		.markdown-reading-view div[data-callout-metadata*="left"].callout {
			margin-inline: var(--float-left-callout-margin-inline);
		}
		.markdown-source-view.mod-cm6 .callout:is(div[data-callout-metadata*="right"]),
		.markdown-reading-view div[data-callout-metadata*="right"].callout {
			margin-inline: var(--float-right-callout-margin-inline);
		}
	}

	/* -- FC Size Options -- */

		/* legacy width option. better to dw, pw and fw options at the top */
		[data-callout-metadata*="-small"].callout {width: var(--float-small-width);}
		[data-callout-metadata*="-medium"].callout {width: var(--float-medium-width);}
		[data-callout-metadata*="-large"].callout {width: var(--float-large-width);}


	/* -- Special Adjustment for Plugins / Markdown Elements -- */

		/* Option for Caption */
		div:is([data-callout-metadata*="caption"]).callout > .callout-content > p .image-embed[alt]:not([alt$=".png"], [alt$=".jpg"], [alt$=".jpeg"], [alt$=".tiff"])::after {content: attr(alt); text-align: center; display: block; font-style: italic; color: var(--text-muted); }
		div:is([data-callout-metadata*="caption"]).callout > .callout-content > p img:not(.emoji) { display: block; margin-right: auto; margin-left: auto;}

		/* Introduce clear to break the float */
			/* .markdown-preview-view h2, *//* remove this as it has weird spacing effect */
			.embedded-backlinks { clear: both; }

		/* for Blockquote underlap the float layout -- to remove by 30Jun2024, no longer needed */
			/* .markdown-preview-view :is(blockquote) { overflow-x: auto; } /* fix for blockquote underlap */
			/* .markdown-preview-view :is(p) { overflow: unset; } /* fix for para not wrapping around float. applicable for Willemstad */

		/* for SNW plugin */
		div:is([data-callout-metadata*="caption"],[data-callout-metadata*="left"],[data-callout-metadata*="right"]).callout > .callout-content > p .snw-embed-preview { display: var(--float-callout-snw-display); width: min-content; height: min-content; }
		div:is([data-callout-metadata*="caption"],[data-callout-metadata*="left"],[data-callout-metadata*="right"]).callout > .callout-content > p .internal-embed.image-embed ~ br {display: none;}


	/* -- Special Adjustment for Themes -- */

		/* Minimal. Minimal Float. Updated for Minimal V7.4.7 */
		/* "Reset" the default "cm-sizer" width but respect Minimal Settings, and require cssclass ".minimal-float" as Minimal own wide table will not work together with float i.e. removing :not(:has(table)) from .markdown-source-view.mod-cm6.is-readable-line-width:not(:has(table)) */
		.minimal-float.markdown-source-view.mod-cm6 {
			.cm-sizer {
				max-width: var(--max-width); width: var(--line-width);
			}
			.cm-contentContainer.cm-contentContainer > .cm-content > div,
			.cm-sizer > .embedded-backlinks,
			.cm-sizer > .inline-title,
			.cm-sizer > .metadata-container {
				max-width: none; width: auto;
			}
		}

		/* Minimal. Previous Minimal Float but with performance issue. Kept for reference until 30 June 2024 */ /*
		:is(body[class*="minimal-tab-title"] .markdown-source-view.mod-cm6.is-readable-line-width:not(:has(table)), .minimal-float.markdown-source-view.mod-cm6) .cm-sizer { max-width: var(--max-width); width: var(--line-width); }

		:is(body[class*="minimal-tab-title"] .markdown-source-view.mod-cm6.is-readable-line-width:not(:has(table)), .minimal-float.markdown-source-view.mod-cm6) .cm-contentContainer.cm-contentContainer>.cm-content>div,
		:is(body[class*="minimal-tab-title"] .markdown-source-view.mod-cm6.is-readable-line-width:not(:has(table)), .minimal-float.markdown-source-view.mod-cm6) .cm-sizer>.embedded-backlinks,
		:is(body[class*="minimal-tab-title"] .markdown-source-view.mod-cm6.is-readable-line-width:not(:has(table)), .minimal-float.markdown-source-view.mod-cm6) .cm-sizer>.inline-title,
		:is(body[class*="minimal-tab-title"] .markdown-source-view.mod-cm6.is-readable-line-width:not(:has(table)), .minimal-float.markdown-source-view.mod-cm6) .cm-sizer>.metadata-container
			{ max-width: none; width: auto; }


		/* Minimal - fix to support Breadcrumbs plugin. Sub to the above LP float fix for Minimal */
			body[class*="minimal-tab-title"].contextual-typography .minimal-float.markdown-preview-view.markdown-preview-view .BC-trail.markdown-preview-sizer { display: flex; }

		/* Minimal - Size Option fix due to !important */
		/* Minimal. Uses body[class*="minimal-tab-title"] as identifier. To override (have higher specificity) the width param. Can be merged to main code later on */
		@media (min-width: 500px){
			body[class*="minimal-tab-title"] .markdown-source-view.mod-cm6.is-readable-line-width .cm-embed-block.cm-callout > div[data-callout-metadata$="small"].callout { width: var(--float-small-width) !important; margin-left: 0 !important; }
			body[class*="minimal-tab-title"] .markdown-source-view.mod-cm6.is-readable-line-width .cm-embed-block.cm-callout > div[data-callout-metadata$="medium"].callout { width: var(--float-medium-width) !important; margin-left: 0 !important; }
		}
		@media (min-width: 750px){
			body[class*="minimal-tab-title"] .markdown-source-view.mod-cm6.is-readable-line-width .cm-embed-block.cm-callout > div[data-callout-metadata$="large"].callout { width: var(--float-large-width); margin-left: 0 !important; }
		}


/* === List Column ===*/
	/* supported for (1) css :has(), (2) yaml cssclass, (3) CT plugin, and (4) MA plugin
		- CSS :has() can be applied to sublists, so no column rule. CT plugin apply to div that houses the ul, so column gap is different
		- xx-column-list for first level only list, but apply anywhere but xx-column-list-block apply at block level. Both require JV's Markdown Attributes plugin
	*/


	/* -- List Column/Grid/Card general styling -- */

		/* hide tag in rendered view, dim it in edit mode and small size */
		:is(div[class*="mcl"].markdown-rendered, .markdown-rendered) a[href*="#mcl"] {display: none;}
		/* :is(div[class*="mcl"].markdown-rendered, .markdown-rendered div[class*="mcl"]) a[href*="#mcl"] {display: none;} */
		.cm-s-obsidian .HyperMD-list-line span[class*="mcl"] {background-color: var(--background-primary) !important; color: var(--text-faint); font-size: 0.9rem; }


	/* -- List Column using YAML cssclass and Markdown Attributes i.e. {.three-column-list-block} -- */

		/* define the column gap and column rule */
		.two-column-list div > ul,   .two-column-list-block,
		.three-column-list div > ul,  .three-column-list-block,
		.four-column-list div > ul,  .four-column-list-block,
		.multi-column-list div > ul,  .multi-column-list-block
			{ column-gap: 3rem; column-rule: var(--col-rule-width) solid var(--col-rule-color); }

		/* define the column count, for fixed number of columns, to subject it to note's width (in future can use @container when installer v1.2.7 widely used ) */
		@media (min-width: 500px ){
			.two-column-list div > ul,   .two-column-list-block {columns: 2; }
			.three-column-list div > ul,  .three-column-list-block {columns: 3; }
			.four-column-list div > ul,  .four-column-list-block {columns: 4; }
		}
		.multi-column-list div > ul,  .multi-column-list-block { column-width: var(--list-min-width); }

		/* Special adjustment for footnotes applied with -colum-list-block -- obsidian creates a <br> tag at the last <li> */
		.footnotes [class$="-column-list-block"] li:last-of-type br:last-of-type {display: none;}


	/* -- List Column Using Tag (using CSS has) -- */

		/* set the column rules at ul level and adjust the margin */
		ul:has(> li > [data-heading] > [href*="#mcl/list-column"]),
		ul:has(> li > [href*="#mcl/list-column"]) {
			margin-top: 0;
            column-width: var(--list-min-width); column-gap: 1rem;
            column-rule: var(--col-rule-width) solid var(--col-rule-color);
        }

		/* give some margin for the div, for first ul only */
		div:has(> ul > li > [href*="#mcl/list-column"]),
		div:has(> ul > li > [data-heading] > [href*="#mcl/list-column"])
			{ margin-top: 0.8em; }

		/* readjust [!blank] display contents */
		div[data-callout*="blank"] > .callout-content:has(li [href*="#mcl/list-column"]) {display: block; margin: 0; padding: 0; }


	/* -- General Adjustment for List Column -- */

		/* Adjustment for misaligned bullets (this is a hack, need to find better solution later) */
		ul:has([href="#mcl/list-column"]) li > .list-bullet::after, /* :has() */
		.markdown-preview-view[class*="column-list"] li > .list-bullet::after, /* yaml cssclass */
		.tag-mcllist-column ul li > .list-bullet::after, /* contextual typography */
		ul[class*="column-list"] li > .list-bullet::after /* markdown attributes */
			{ position: relative; }


	/* -- Special Adjustment for Plugins for List Column -- */

		/* for Custom Classes */
		div.cc-container:has(li > [href="#mcl/list-column"]) { width: 100%; }



/* === List Grid (using hashtag) === */
	/* supported (1) :has() and (2) Contextual Typography plugin */

	/* -- Main Code -- */

		ul:has(> li > [data-heading] > [href*="#mcl/list-grid"]),
		ul:has(> li > [href*="#mcl/list-grid"]),
		div[class*="mcllist-grid"] ul:first-child
			{ display: grid; grid-template-columns: repeat(auto-fit,minmax(var(--list-grid-min-width),1fr)); }

		ul:has(> li > [data-heading] > [href*="#mcl/list-grid-wide"]),
		ul:has(> li > [href*="#mcl/list-grid-wide"]),
		div[class*="mcllist-grid-wide"] ul:first-child
			{ grid-template-columns: repeat(auto-fit,minmax(var(--list-grid-wide-min-width),1fr)); }

		ul:has(> li > [data-heading] > [href*="#mcl/list-grid"]) > li:not(:last-of-type),
		ul:has(> li > [href*="#mcl/list-grid"]) > li:not(:last-of-type),
		div[class*="mcllist-grid"] ul:first-child > li:not(:last-of-type)
			{ padding-right: 1.6em; }

		ul:has(> li > [data-heading] > [href*="#mcl/list-grid-sm"]),
		ul:has(> li > [href*="#mcl/list-grid-sm"]),
		div[class*="mcllist-grid-sm"] ul:first-child
			{ --list-grid-min-width: 20%; }


		/* - dashboard style, page level only, apply to any first level */
		/* -- applicable only when width > 400pt, else just single column */
		/* grid list block level cannot be done, it breaks formatting */
		@media (min-width: 500px) {
			.two-column-grid-list div > ul { display: grid; grid-column-gap:3em; grid-template-columns:repeat(2,1fr);}
		}
		@media (min-width: 600px) {
			.three-column-grid-list div > ul { display: grid; grid-column-gap:3em; grid-template-columns:repeat(3,1fr);}
		}



/* === List Card (using hashtag) === */
	/* supported (1) :has() and (2) Contextual Typography plugin */

	body {
		--mcl-card-header-border-width: 1px;
		--mcl-card-bg-color: var(--background-secondary);
		--mcl-card-gap: 0.2em;
		--mcl-card-border-width: 1px;
		--mcl-card-border-color: var(--background-modifier-border);
	}

	/* -- Main Code -- */

		/* make the list grid, remove some ul padding */

		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), [class*="mcllist-card"]) ul:first-child { display: grid; grid-template-columns: repeat(auto-fit,minmax(var(--list-grid-min-width),1fr)); margin-block-start: 0.5em; }
		:is(div:has(> ul [data-heading*="#mcl/list-card-wide"]), [class*="mcllist-card-wide"]) ul:first-child { grid-template-columns: repeat(auto-fit, minmax(var(--list-grid-wide-min-width),1fr));}
		/* unindent first level bullet */
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), .tag-mcllist-card) ul ul:not(ul ul ul) { padding-left: 0.1em; } /* with v1.6 this is somewhat redundant */
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), .tag-mcllist-card) ul ul:not(ul ul ul) > li { margin-inline-start: 0; }
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), div:has(> ul [data-heading*="#mcl/list-card"]) .callout-content, .tag-mcllist-card, .tag-mcllist-card .callout-content) > ul { padding-left: 0; }
		:is(.is-mobile .markdown-preview-section) :is(div:has([data-heading*="#mcl/list-card"]), .tag-mcllist-card) :is(ol:not(ol ol ol),  ul:not(ul ul ul)) {padding-left: 0;}
		/* reposition the collapse indicator and hover behaviour */
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), div:has(> ul [data-heading*="#mcl/list-card"]) .callout-content, .tag-mcllist-card, .tag-mcllist-card .callout-content) > ul > li {position: relative;}
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), div:has(> ul [data-heading*="#mcl/list-card"]) .callout-content, .tag-mcllist-card, .tag-mcllist-card .callout-content) > ul > li:hover > .collapse-indicator,
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), div:has(> ul [data-heading*="#mcl/list-card"]) .callout-content, .tag-mcllist-card, .tag-mcllist-card .callout-content) > ul > li > ul > li:hover > .collapse-indicator {opacity: 1;}
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), div:has(> ul [data-heading*="#mcl/list-card"]) .callout-content, .tag-mcllist-card, .tag-mcllist-card .callout-content) > ul > li > .collapse-indicator,
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), div:has(> ul [data-heading*="#mcl/list-card"]) .callout-content, .tag-mcllist-card, .tag-mcllist-card .callout-content) > ul > li > ul > li > .collapse-indicator {position: absolute; right: 0.7em; padding-right: 0;}
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), .tag-mcllist-card) ul::before {display: none;}
		/* decorate the first heading for cards */
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [data-heading*="#mcl/list-card"]) .callout-content, .tag-mcllist-card, .tag-mcllist-card .callout-content) > ul > li:not(.is-collapsed) > [data-heading] {border-bottom: var(--mcl-card-header-border-width) solid var(--mcl-card-border-color); margin-bottom: 0.2em;}
		/* hide the list bullet for list-card for first and second level */
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), .tag-mcllist-card) > div > div > ul > li > .list-bullet::after,
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), .tag-mcllist-card) > div > div > ul > li > ul > li > .list-bullet::after,
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), .tag-mcllist-card) > ul > li::before,
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), .tag-mcllist-card) > ul > li > ul > li::before,
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), .tag-mcllist-card) > ul > li > .list-bullet::after,
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), .tag-mcllist-card) > ul > li > ul > li > .list-bullet::after {visibility: hidden;}
		/* remove the indentation guide */
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), .tag-mcllist-card) ul:not(ul ul ul ul)::before {--indentation-guide-width: 0;}
		.markdown-rendered.show-indentation-guide :is(div:has(> ul [data-heading*="#mcl/list-card"]), .tag-mcllist-card) li > ul::before,
		.markdown-rendered.show-indentation-guide :is(div:has(> ul [data-heading*="#mcl/list-card"]), .tag-mcllist-card) li > ol::before {border-right: 0; border-left: 0; }
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), .tag-mcllist-card) li {list-style: none;}
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), .tag-mcllist-card) li li li {list-style: circle;}
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), .tag-mcllist-card) .callout ul:not(ul ul) > li,
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), .tag-mcllist-card) ul:not(ul ul) > li
			{ margin-inline: var(--mcl-card-gap); margin-bottom: calc(var(--mcl-card-gap)*2); padding: 0.3em 0.5em; outline: var(--mcl-card-border-width) solid var(--mcl-card-border-color); border-radius: 0.5em; background-color: var(--mcl-card-bg-color);}
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), .tag-mcllist-card) ul:not(ul ul) > li img {width: 100%;}
		:is(div:has(> ul [data-heading*="#mcl/list-card"]), div:has(> ul [href*="#mcl/list-card"]), .tag-mcllist-card) ul img {margin: 0; float: none;}


	/* -- Special Adjustment for Themes -- */

		/* Sanctum */
		.markdown-rendered .tag-mcllist-card ul img[alt*=right] {margin: 0;}



/* === Style Settings === */

/* @settings

name: Modular CSS Layout - Multi Column
id: modular-css-layout-mc
settings:

    -
        id: multi-column-title
        title: Multi Column Callout Settings
        type: heading
        level: 1
		collapsed: true

	-
        id: mc-callout-general-title
        title: MCC -- General
        type: heading
        level: 2
		collapsed: false
	-
		id: mcc-img-snw-display
		title: Hide SNW indicator for images in MC Callout
		type: variable-select
		default: none
		options:
			-
				label: Show
				value: inline
			-
				label: Hide
				value: none

	-
        id: mc-callout-width-title
        title: MCC -- Width
        type: heading
        level: 2
		collapsed: false
    -
        id: callout-min-width
        title: Minimum Sub-Callout Width
        description: for sub-callout in [!multi-column]. in px units
        type: variable-number-slider
        default: 200
        min: 100
        max: 500
        step: 50
		format: px
	-
        id: callout-nowrap-min-width
        title: Minimum NO-WRAP Sub-Callout Width
        description: for sub-callout in [!multi-column|no-wrap]. in px units
        type: variable-number-slider
        default: 250
        min: 100
        max: 500
        step: 50
		format: px

	-
        id: mc-callout-gap-title
        title: MCC -- Gap & Margin
        type: heading
        level: 2
		collapsed: false
    -
        id: callout-gap
        title: Sub-Callout Gap (any unit)
        description: NO spacing between figure and unit
        type: variable-text
        default: 1em
	-
		id: callout-margin
		title: Sub-Callout Margin (any unit)
		description: to allow some spacing for box-shadow
		type: variable-text
		default: 0px



	-
        id: float-callout-title
        title: Float Callout Settings
        type: heading
        level: 1
		collapsed: true

	-
        id: float-callout-general-title
        title: FC -- General
        type: heading
        level: 2
		collapsed: false

	-
		id: float-callout-snw-display
		title: Hide SNW indicator in Callout Float / Aside
		type: variable-select
		default: none
		options:
			-
				label: Show
				value: inline-block
			-
				label: Hide
				value: none

	-
        id: float-width-title
        title: FC -- Width
        type: heading
        level: 2
		collapsed: false
    -
        id: float-small-width
        title: Floating Callout Width - Small (in px)
        type: variable-number-slider
        default: 300
        min: 200
        max: 450
        step: 50
		format: px
    -
        id: float-medium-width
        title: Floating Callout Width - Medium (in px)
        type: variable-number-slider
        default: 400
        min: 300
        max: 550
        step: 50
		format: px
    -
        id: float-large-width
        title: Floating Callout Width - Large (in px)
        type: variable-number-slider
        default: 600
        min: 500
        max: 750
        step: 50
		format: px

	-
        id: float-gap-title
        title: FC -- Gap & Margin
        type: heading
        level: 2
		collapsed: false
	-
	    id: float-callout-top-margin
		title: Adjust top margin for Float Left and Float Right
		description: Can use em or px unit
	    type: variable-text
	    default: 0em
	-
	    id: float-left-callout-margin-inline
		title: Adjust left-right margin for Float Left Callout
		description: Enter in this order - "left right". Can use em or px unit
		type: variable-text
	    default: 0px 12px
	-
	    id: float-right-callout-margin-inline
		title: Adjust left-right margin for Float Right Callout
		description: Enter in this order - "left right". Can use em or px unit
	    type: variable-text
	    default: 12px 0px



    -
        id: mc-list-column-title
        title: List Column
		description: using `{.xxx-column-list-xxx}` and `#mcl/list-column`
        type: heading
        level: 1
		collapsed: true
	-
        id: list-column-width-title
        title: Width control for List Column
        type: heading
        level: 2
		collapsed: false
    -
        id: list-min-width
        title: Minimum Column Width (in px)
        type: variable-number-slider
        default: 200
        min: 100
        max: 500
        step: 50
		format: px

	-
        id: list-column-deco-title
        title: Decoratives control for List Column
        type: heading
        level: 2
		collapsed: false
	-
        id: col-rule-width
        title: Ruler (vertical line between columns) width for List Column
		description: in px unit. Set to 0 to disable ruler
        type: variable-number-slider
        default: 1
        min: 0
        max: 4
        step: 1
		format: px
    -
        id: col-rule-color
        title: Ruler (vertical line between columns) color for List Column
		type: variable-themed-color
		format: hsl
		opacity: true
		default-light: '#'
		default-dark: '#'


	-
        id: mc-list-grid-title
        title: List Grid and List Card
		description: using `#mcl/list-grid` and `#mcl/list-card`
        type: heading
        level: 1
		collapsed: true

	-
        id: list-grid-card-width-title
        title: Width control for List Grid and List Card
        type: heading
        level: 2
		collapsed: false
	-
        id: list-grid-min-width
        title: Minimum width for normal List Grid/Card
		description: For `#mcl-list-grid` or `#mcl-list-card`. Can use em or px unit
		type: variable-text
		default: 250px
	-
        id: list-grid-wide-min-width
        title: Minimum width for Wide List Grid/Card
		description: For `#mcl/list-grid-wide` or `#mcl/list-card-wide`. Can use em or px unit
		type: variable-text
		default: 350px

	-
        id: list-card-deco-title
        title: Decoratives control for List Card
        type: heading
        level: 2
		collapsed: false
	-
		id: mcl-card-header-border-width
		title: Bottom border for first header in List Card
		description: Can use em or px unit. Set to 0 to disable the border
		type: variable-text
		default: 1px
	-
		id: mcl-card-bg-color
		title: Background color for List Card
		type: variable-themed-color
		format: hsl
		opacity: true
		default-light: '#'
		default-dark: '#'
	-
        id: mcl-card-gap
        title: Gap between cards for List Card
		description: Can use em or px unit
		type: variable-text
		default: 0.2em
	-
        id: mcl-card-border-width
        title: Border width for each card in List Card
		description: Can use em or px unit. Set to 0 to disable the border
		type: variable-text
		default: 1px
	-
		id: mcl-card-border-color
		title: Border color for each card in List Card
		type: variable-themed-color
		format: hsl
		opacity: true
		default-light: '#'
		default-dark: '#'

*/

```

---
#### How to use

```markdown
> [!multi-column]
>
>> [!note]+ Use Case
>> Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
>> ##### User Case Background
>> Vitae nunc sed velit dignissim sodales. In cursus turpis massa tincidunt dui ut ornare lectus.
>
>> [!warning]+ Resources
>> #### Requirement
>> - Lorem ipsum dolor sit amet
>> - Vitae nunc sed velit dignissim sodales.
>> - In cursus turpis massa tincidunt dui ut ornare lectus.
>
>> [!todo]+
>> - [x] Define Use Case
>> - [ ] Craft User Story
>> - [ ] Develop draft sketches
```

> note that when you insert callout within callout, the line separating the callouts should only use single angle bracket (">")

Tips: Make the callouts individually. then select them all and use the `ctrl + .` shortcut to wrap them on multi-column, it is a bit bitchy to edit otherwise.

Note: Unfortunately does not combo well with other CSS like for example the labels one:

![[Obsidian - CSS Snippets - Label callout broken on multi-column..png]]

![[Obsidian - CSS Snippets label callout multicolumn.png]]
I was going to fix that but they’re oddly entertaining

![[Obsidian - CSS Snippets-1.png]]


# Please put up to standard
## Callout Asides   

### SideNotes

- **author**: Huajin
- **source**: [Github](https://github.com/xhuajin/obsidian-sidenote-callout?tab=readme-ov-file)
- **Style Settings**: Yes

Options:
![[Obsidian - CSS Snippets - Sidenotes by Huajin.png]]
![[Obsidian - CSS Snippets Sidenote by Huajin 2.png]]

![[Obsidian - CSS Snippets Sidenote Huajin 3.png]]

- !  Way too big to edit willy nilly
- ! Not responsive for smaller window sizes
- $ Style Settings helps

#### Code:

###### Way too fucking big 
```css
/*
author: Huajin
reference: 
  https://discord.com/channels/686053708261228577/702656734631821413/1155147566615367680
  https://discord.com/channels/686053708261228577/702656734631821413/1073456247849881610
*/

/* @settings

name: SideNote Callout
id: sidenote-callout
settings:
  -
    id: top-sidenote-callout-title
    title: Sidenote Callout Title to Top
    title.zh: 边注标题置于顶部
    type: class-toggle
    default: false
  -
    id: top-left-sidenote-callout-title-position
    title: Top Left Sidenote Callout Title Position
    title.zh: 标注在顶部时，左边注的标题位置
    type: class-select
    default: l-center-callout-title
    options:
      -
        label: left
        value: l-left-callout-title
      -
        label: center
        value: l-center-callout-title
      -
        label: right
        value: l-right-callout-title
  -
    id: top-right-sidenote-callout-title-position
    title: Top Right Sidenote Callout Title Position
    title.zh: 标注在顶部时，右边注的标题位置
    type: class-select
    default: r-center-callout-title
    options:
      -
        label: left
        value: r-left-callout-title
      -
        label: center
        value: r-center-callout-title
      -
        label: right
        value: r-right-callout-title
  -
    id: sidenote-backgound
    title: Callout Background
    title.zh: Callout背景
    description: enable background color
    description.zh: 开启背景色
    type: class-toggle
    default: false
  -
    id: aside-width
    title: sidenote width
    title.zh: 边注宽度
    description: The width of the sidenote
    description.zh: 边注的宽度
    type: variable-number-slider
    default: 200
    min: 150
    max: 300
    step: 10
    format: px
  -
    id: aside-offset
    title: sidenote offset
    title.zh: 边注与正文的间距
    description: The offset between the sidenote and the text(default is 16px)
    description.zh: 边注与正文的间距(默认为16px)
    type: variable-number-slider
    default: 16
    min: 0
    max: 50
    step: 1
    format: px
  -
    id: hide-sidenote-callout-fold-icon
    title: Hide Fold Icon
    title.zh: 隐藏折叠图标
    type: class-toggle
    default: false
*/

body {
  --aside-width: 200px;
  --aside-offset: var(--size-4-4);
  --line-width: var(--file-line-width, --line-width);
}

.markdown-source-view.mod-cm6 .cm-content > .cm-callout:has(.callout[data-callout-metadata*="aside"])[contenteditable=false]  {
  contain: none !important;
  overflow: visible;
}

.markdown-source-view.mod-cm6 .cm-content > .cm-callout:has(.callout[data-callout-metadata*="aside"])[contenteditable=false]>.markdown-rendered {
  overflow: visible;
}

.cm-callout:has(.callout[data-callout-metadata*="aside"])[contenteditable=false]>.edit-block-button {
  display: none;
}

:is(.markdown-source-view .cm-callout, div:not([class])):has(> .callout[data-callout-metadata*="aside"]) {
  position: relative;
  overflow: visible;
}

.callout[data-callout-metadata*="aside"] {
  /* --aside-offset: var(--size-4-4); */
  position: absolute;
}

.callout[data-callout-metadata*="aside-l"] {
  left: calc(-1 * (var(--aside-width) + var(--aside-offset)));
  right: calc(100% + var(--aside-offset));
}

.callout[data-callout-metadata*="aside-r"] {
  left: calc(var(--file-line-width) + var(--aside-offset));
  right: calc(-1 * var(--aside-width));
}

/* .markdown-reading-view .callout[data-callout-metadata*="aside-l"] {
  left: calc(50vw - var(--file-line-width)/2 - var(--aside-width) - 2 * var(--aside-offset));
  right: calc(50vw + var(--file-line-width)/2);
}

.markdown-reading-view .callout[data-callout-metadata*="aside-r"] {
  left: calc(var(--file-line-width) + 2 * var(--aside-width));
  right: calc(50vw - var(--file-line-width)/2 - var(--aside-width) - 2 *var(--aside-offset));
}   */

@media (hover: hover) {
  .markdown-source-view.mod-cm6 .cm-embed-block:has(> div > [data-callout-metadata*="aside"]):hover {
    overflow: visible;
  }
  .markdown-source-view.mod-cm6 .cm-embed-block:not(.cm-table-widget):hover {
    box-shadow: unset;
  }
}

/* ------------ */

.callout[data-callout-metadata*="aside"] {
  --block-spacing: 0.75rem;
  --speaker-block-width: 20%;
  margin: 0px;
  padding: 0px;
  display: grid;
  background-color: var(--background-primary) !important;
  border: none;
}

.sidenote-backgound .callout[data-callout-metadata*="aside"] {
  background-color: rgba(var(--callout-color), 0.1) !important;
  padding-bottom: 10px;
}
.callout[data-callout-metadata*="aside"] {
  grid-template-columns: var(--speaker-block-width) calc(100% - var(--speaker-block-width));
}

.top-sidenote-callout-title .callout[data-callout-metadata*="aside"] {
  grid-template-columns: unset;
}

.callout[data-callout-metadata*="aside"] .callout-title {
  height: calc(100% - var(--block-spacing));
  text-align: right;
  word-wrap: break-word;
  border-right: 3px solid;
  border-bottom: unset;
  flex: 1 0 auto;
  color: rgb(var(--callout-color)) !important;
  background-color: unset !important;
  /* padding-right: var(--block-spacing); */
  padding: 0;
}
.callout[data-callout-metadata*="aside"] .callout-title {
  display: inline-block;
}

body:not(.top-sidenote-callout-title) .setting-item[data-id="top-left-sidenote-callout-title-position"],
body:not(.top-sidenote-callout-title) .setting-item[data-id="top-right-sidenote-callout-title-position"] {
  display: none;
}

.top-sidenote-callout-title .callout[data-callout-metadata*="aside"] .callout-title {
  display: flex;
  flex-direction: row-reverse;
}

.callout[data-callout-metadata*="aside"] .callout-title-inner {
  font-weight: var(--bold-weight) !important;
  color: rgb(var(--callout-color)) !important;
  width: 1ch;
  margin: 0 auto;
  text-align: left;
}

.top-sidenote-callout-title .callout[data-callout-metadata*="aside"] .callout-title-inner {
  margin: 0 auto;
  width: unset;
}

.callout[data-callout-metadata*="aside"] .callout-title-inner {
  margin: 0 auto;
}

.l-left-callout-title .callout[data-callout-metadata*="aside-l"] .callout-title-inner {
  margin-left: var(--block-spacing);
}

.l-right-callout-title .callout[data-callout-metadata*="aside-l"] .callout-title-inner {
  margin: 0 var(--block-spacing);
}

.r-left-callout-title .callout[data-callout-metadata*="aside-r"] .callout-title-inner {
  margin-left: var(--block-spacing);
}

.r-right-callout-title .callout[data-callout-metadata*="aside-r"] .callout-title-inner {
  margin: 0 var(--block-spacing);
}

.callout[data-callout-metadata*="aside"]>* {
  margin-top: var(--block-spacing);
}

.callout[data-callout-metadata*="aside"]>.callout-title>.callout-icon {
  display: none;
}

.hide-sidenote-callout-fold-icon .callout[data-callout-metadata*="aside"] .callout-fold {
  display: none;
}

.callout[data-callout-metadata*="aside"]>.callout-title>.callout-fold,
.callout[data-callout-metadata*="aside"]>.callout-title>.callout-fold.is-collapsed {
  padding: 0;
  justify-content: center;
}

.callout[data-callout-metadata*="aside"]>.callout-content {
  padding: 0px var(--block-spacing);
  border-top: unset;
  max-height: 200px;
  overflow-y: auto;
}

.callout[data-callout-metadata*="aside"]>.callout-content>p:first-child {
  margin-top: 0px;
}

.callout[data-callout-metadata*="aside"]>.callout-content>p:last-child {
  margin-bottom: 0px;
}

.callout[data-callout-metadata*="aside"]>.callout-content::-webkit-scrollbar-thumb {
  width: 11px;
  height: 11px;
  background-color: transparent !important;
}

.callout[data-callout-metadata*="aside"]>.callout-content:hover::-webkit-scrollbar-thumb {
  background-color: var(--scrollbar-thumb-bg) !important;
}

/* ------- */

@media print {
  .callout[data-callout-metadata*="aside-l"] {
    left: 0;
    right: calc(100% - var(--aside-width));
  }
  .callout[data-callout-metadata*="aside-r"] {
    left: calc(100% - var(--aside-width));
    right: 0;
  }
  div:not(.callout-content)>p {
    width: calc(100% - 2 * var(--aside-width));
    margin: 0 auto;
  }
}
```

---
#### How to use

If you want the annotation to appear on the left side, you should phrase it like this.

```
> [!NOTE|aside-l] annotation
> annotation on the left side
```

If you want the annotation to appear on the right side, change aside-l to .

```
> [!NOTE|aside-r] annotation
> annotation on the right side
```

The folding syntax of callouts is also applicable.

```
> [!NOTE|aside-l]+ annotation
> Default-expanded annotations.
```

```
> [!NOTE|aside-r]- annotation
> Default-collapsed annotations.
```

Try different types of callouts.

```
> [!ERROR|aside-l] ERROR Style
> Other style is available too.(important, tip, cite and even your customized callout styles.)
```


> [!NOTE|sidenote-l]- Note
> I like this for very discrete sidenotes
#### Can you find them?
> [!Example|sidenote-r] 注釈
> - !  Very little space here
> - [ ] Not great for checklists

It really messes the CSS wth the title on top if you ask me.
It clearly wasn’t built for this, ~={red}and it has the limitation of not being responsive if you make the window smaller.=~

> [!Example] Try customizing it
> The title on the back was better used for Kanji, it doesn’t look as good as “Askride” on top, but it has its advantages.
> 
> The CSS Settings don’t create more options.
> 
> I propose tweaking the files to call this one `sidenote` and `askride` as the true `aside`.  Then making raw variables of the sidenotes
> 

#### My Tweaks

- Changed their name from `aside` to `sidenotes`
- Used Style settings to change a bit of the Width.

##### Want to change

- Change font.
- Make responsive fusing with [This thing](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Sidenote%20callout%2002.md)
- Hard code the width
- Make a second type of sidenote where it has background

### Aside (“Askride”)

I have collected several types of asides.

I really enjoy call out css because you are technically wrapping it all under a div, but if you just have some flat markdown you are not subject to html reading.

- **author**: Sail Kite V
- **source**: [Github](https://github.com/sailKiteV/Obsidian-Snippets-and-Demos/blob/main/CalloutAsides/CalloutAsides.css)
- **Style Settings**: No

![[Obsidian - CSS Snippets Askide Sail Krite.png]]

- $ Positives - Very simple.
- ! Not responsive, but you at least know something is there on smaller windows.
#### Code:

```css
/* aside functionality as a custom callout
   use "askide" instead of "aside" due to compatiblity, e.g.
   
   > [!example|askide-r] something
   > 
   > some content
 */
.callout[data-callout-metadata*="askide"] {
    /* change these values as desired */
    --askide-width: 200px;
    --askide-offset: var(--size-4-4);

    /* leave anything that is here alone */
    position: absolute;
}
:is(.markdown-source-view .cm-callout, .el-div):has(> .callout[data-callout-metadata*="askide"]) {
    position: relative;
    overflow: visible;
    contain: none !important;
}
.callout[data-callout-metadata*="askide-l"] {
    left: calc( -1 * (var(--askide-width) + var(--askide-offset)));
    right: calc( 100% + var(--askide-offset));
}
.callout[data-callout-metadata*="askide-r"] {
    left: calc( 100% + var(--askide-offset));
    right: calc( -1 * (var(--askide-width) + var(--askide-offset)));
}
@media (hover: hover) {
    .markdown-source-view.mod-cm6 .cm-embed-block:has(> div > [data-callout-metadata*="askide"]):hover {
        overflow: visible;
    }
}

body {
    --editor-wrap-callout-width: 30%;
}
.cm-callout:has(> div > .callout[data-callout-metadata*="editor-wrap"]) {
    width: var(--editor-wrap-callout-width);
    float: right;
}
.cm-callout:has(> div > .callout[data-callout-metadata*="editor-wrap-l"]) {
    float: left;
}
.markdown-source-view.mod-cm6 .cm-content .cm-callout:has(> div > .callout[data-callout-metadata*="askide"]) {
    contain: none !important;
}

```

---
#### How to use

Try to use them before the thing you want to have them beside.

```markdown
   > [!example|askide-r] something
   > 
   > some content test test test

   > [!example|askide-l] something
   > 
   > some content test test test

```

   > [!example|aside-r] something
   > 
   > some content test test test
   ###
   
   > [!danger|aside-l] something
   > 
   > some content test test test

> [!NOTE] Callout Asides
> [By Sail Krite](https://github.com/sailKiteV/Obsidian-Snippets-and-Demos/blob/main/CalloutAsides/CalloutAsides.css)
> 
> Use your regular callouts but add a class. `> [!example|askide-r] something`, use l- or -r
> 
> 

#### My Tweaks

##### Done:
- Changes askide to aside.
##### Want to do:
- I want to add a dotted border.
- Make it responsive fusing with [This thing](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Sidenote%20callout%2002.md)

### Wiki Asides


## Emacs Bulletlist


>[!info] Emacs Bullet List
> [By Lilian Pouliquen, Wreckable and LukeSKY75_](https://gist.github.com/lilian-pouliquen/358fd4ecaff739755fcd3db4c5bec5b0)
![[Obsidian - CSS Snippets - Emacs bulletlist.png]]
# Dropped

## Didn’t work


### Sweet Sidenotes
Version 1.0 didn’t work.

> [!NOTE] Sweet Sidenotes
> [By Budino Surely Sweet](https://github.com/BudinoSurelySweet/Obsidian-Sweet-Sidenotes/tree/main)
> 
> Make callouts with `>[!sidenote]` or `>[!sidenote|left]`  and they will be read on the sides instead.
> 
> You can modify their size too like `>!sidenote| left small` 
> There are 4 adjustment: small, medium, large, larger.
> 


> [!sidenote]
> Nachos

> [!sidenote|left]
> Nachos
d



# Want to Tweak

[Tutorial](https://briannalaird.com/content/blog-posts/2025-06-17-making-callouts-obsidian.html)

- [[#Label callout]] 
	1. Add dotted border.
	2. Lower the color scheme, idk.
	3. The svg is configured to not show up. What about making images, though?
- [Outlined Callout](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Callout%20styling%20-%20Outlined%20callout.md)
	1. It is way too damn generalized. I love the style, but I’d rather have it be through metadata.
- [Power Callout](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Callout%20styling%20-%20Power%20callouts.md)
	1. Seems like a good opportunity to tweak the shadow css
- [Quote Callout](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Callout%20styling%20-%20Quote%20callout.md)
	1. Seems useful for Mori.
	2. I’m more interested in using an image of my own.
	3. Putting the `.callout[data-callout="quote"] .callout-content p:last-child {` for quotes is a nice idea for other callouts.
- [BlockQuote Styling](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Blockquote%20styling%2003.md)
	- This use `<cite>` for its cool css styling. ==Using the quote call out from that would be interesting==
- [Scroller](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Callout%20styling%20-%20Scroller%20callout.md) - No idea just think it is useful.
- [Sleek Callout](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Callout%20styling%20-%20Sleek%20callout%20(AnuPpuccin%20theme).md) 
	1. Replicate with metadata
	2. Combo it with akside and cards.
- [Callout Icon Top Right](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Callout%20icon%20to%20the%20top%20right%20corner.md) - Advanced Mori CSS tbh.
- [Link types](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Link%20styling%2001.md) - Might be worth the trouble when you’re bored.
- [Tag Styling](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Tags%20styling%20-%20Target%20specific%20tag.md) - Combo with [[#Checkboxes - Priority checkboxes]].
- 
- 
# Really should try

- $ [TRY THIS ONE FIRST](https://github.com/efemkay/obsidian-modular-css-layout?tab=readme-ov-file)

- ! [Try this one](https://github.com/MatiasTK/obsidian-callout-extras), it is great and ironically the example is shitty documentation css

- [Media Grid](https://github.com/zremboldt/obsidian-media-grid)

- [Timeline](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Callout%20styling%20-%20Timeline%20callout.md) - Because the timeline plugin is a bit overkill sometimes.
- [Progress Bar](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Checkboxes%20-%20Progress%20bar%20checkboxes.md) - Because roadmap
- [Image Zoom](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Image%20styling%20-%20Zoom%20image.md) - Should be native, some plugins are impossible to check.
- [Properties in Two Columns](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Properties%20into%20two%20columns.md) You saw the mori Vault.
- [Properties on Hover](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Properties%20on%20hover.md) You saw the Mori Vault.
- [Callout Aside](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Sidenote%20callout%2001.md) You have one that is basically that. Look into why one is better than the other.

[Callout - Asides - SlRvb's Documentation - Obsidian Publish](https://publish.obsidian.md/slrvb-docs/ITS+Theme/Callouts/Callout+-+Asides)

#### Linkdump

Wouldn’t be one if github links weren’t shit



[Obsidian-CSS-Snippets/Sselectionnippets/Callout styling - Wikipedia like infobox.md at Collection · r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets · GitHub](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Callout%20styling%20-%20Wikipedia%20like%20infobox.md)


[Obsidian-CSS-Snippets/Snippets/Callout styling - Sleek callout (AnuPpuccin theme).md at Collection · r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets · GitHub](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Callout%20styling%20-%20Sleek%20callout%20(AnuPpuccin%20theme).md)


[CSS - Embedded Callout](https://wiki.sascha-kasper.com/obsidian/tweaks/css-embedded-callout/) - would be nice to make this one into a “dotted line” one.

[MC Callout and List Card | Modular CSS Layout](https://efemkay.github.io/obsidian-modular-css-layout/showcases/mc-callout-list-card/)

[GitHub - efemkay/obsidian-modular-css-layout: CSS Layout hack for Obsidian.md](https://github.com/efemkay/obsidian-modular-css-layout?tab=readme-ov-file) - Multi column one is GREAT. gallery cards might be worth a try, and float mage is interesting.
[Multi Column | Modular CSS Layout](https://efemkay.github.io/obsidian-modular-css-layout/multi-column/)


[Snippets: Callouts and Kanban Plugin restyle for Minimal Theme - Share & showcase - Obsidian Forum](https://forum.obsidian.md/t/snippets-callouts-and-kanban-plugin-restyle-for-minimal-theme/73923)

[Timeline Custom-CSS - Share & showcase - Obsidian Forum](https://forum.obsidian.md/t/timeline-custom-css/20406/5)

[Make A Timeline - Help - Obsidian Forum](https://forum.obsidian.md/t/make-a-timeline/46459)




# Others

[Obsidian-Snippets-and-Demos/CalloutAsides/CalloutAsides.css at main · sailKiteV/Obsidian-Snippets-and-Demos · GitHub](https://github.com/sailKiteV/Obsidian-Snippets-and-Demos/blob/main/CalloutAsides/CalloutAsides.css)
[GitHub - r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets: Welcome to the ObsidianMD CSS Snippets repository, a collection of CSS code snippets to enhance the user interface elements of ObsidianMD](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets)

[Obsidian-CSS-Snippets/Snippets/Checkboxes - Origami theme.md at Collection · r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets · GitHub](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Checkboxes%20-%20Origami%20theme.md)


[Obsidian-CSS-Snippets/Snippets/Blockquote styling 03.md at Collection · r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets · GitHub](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Blockquote%20styling%2003.md)

[Obsidian-CSS-Snippets/Snippets/Callout icon to the top right corner.md at Collection · r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets · GitHub](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Callout%20icon%20to%20the%20top%20right%20corner.md)



[Obsidian-CSS-Snippets/Snippets/Code block styling 02.md at Collection · r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets · GitHub](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Code%20block%20styling%2002.md)


[Obsidian-CSS-Snippets/Snippets/Callout styling - Timeline callout.md at Collection · r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets · GitHub](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Callout%20styling%20-%20Timeline%20callout.md)

[Obsidian-CSS-Snippets/Snippets/Callout styling - Label callout.md at Collection · r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets · GitHub](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Callout%20styling%20-%20Label%20callout.md)

[Obsidian-CSS-Snippets/Snippets/Properties into two columns.md at Collection · r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets · GitHub](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Properties%20into%20two%20columns.md)

[Obsidian-CSS-Snippets/Snippets/Sidenote callout 02.md at Collection · r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets · GitHub](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Sidenote%20callout%2002.md)

[Obsidian-CSS-Snippets/Snippets/Sidenote callout 01.md at Collection · r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets · GitHub](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Sidenote%20callout%2001.md)

[Obsidian-CSS-Snippets/Snippets/Unordered list styling 02.md at Collection · r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets · GitHub](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Unordered%20list%20styling%2002.md)

[Obsidian-CSS-Snippets/Snippets/Properties into two columns.md at Collection · r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets · GitHub](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Properties%20into%20two%20columns.md)


[2 column front matter or inline dropdown? : r/ObsidianMD](https://www.reddit.com/r/ObsidianMD/comments/1m4l6c2/2_column_front_matter_or_inline_dropdown/)


# Customization (mostly callouts)

[Obsidian Callouts and building your own CUSTOM callouts. - YouTube](https://www.youtube.com/watch?v=2ZXFbPYvlII)

### Plans

Not just tweaks of existing ones.

1. [Use autoflow grid](https://github.com/r-u-s-h-i-k-e-s-h/Obsidian-CSS-Snippets/blob/Collection/Snippets/Properties%20into%20two%20columns.md) for a callout that is just that. No background, nothing. Just 2 columns.