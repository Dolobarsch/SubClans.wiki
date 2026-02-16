# SubClans – Localization & Translation Guide

This page documents how **localization and translations** are implemented in the **SubClans** mod for  
*Mount & Blade II: Bannerlord*.

It is intended for:

- Mod contributors
- Translators
- Developers adding new languages

---

## Overview

SubClans uses Bannerlord’s native **XML-based localization system**.

Each language consists of:

- A language definition file (`language_data.xml`)
- One or more string tables (`std_subclans_strings_xml_*.xml`)

The **base (English)** strings act as the reference and fallback.

---

## Folder Structure

Translations are stored under:


<pre>
ModuleData/
└── Languages/
    ├── CNs/
    │   ├── language_data.xml
    │   └── std_subclans_strings_xml_zho-CN.xml
    ├── CNt/
    │   ├── language_data.xml
    │   └── std_subclans_strings_xml_zho-HK.xml
    ├── DE/
    │   ├── language_data.xml
    │   └── std_subclans_strings_xml_ger-DE.xml
    └── std_subclans_strings_xml.xml   ← Base (English)
</pre>

*Each language has its own folder and language descriptor.*

---

##  Base Language File (English)

The file below is the **authoritative source of all string IDs**:

### std_subclans_strings_xml.xml

<syntaxhighlight lang="xml">
<?xml version="1.0" encoding="utf-8"?>
<base type="string">
  <tags>
    <tag language="English" />
  </tags>
  <strings>
    <string id="SubClans_BranchFormal" text="{LEADER}'s {SOURCE_CLAN} {SUFFIX}" />
    <string id="SubClans_BranchInformal" text="{LEADER} {SUFFIX}" />
    <string id="SubClans_SplitInfo" text="{SOURCE_CLAN} has founded {NEW_CLAN} under {LEADER}." />
    <string id="SubClans_PlayerInfo" text="Your clan has reorganized: {SOURCE_CLAN} created {NEW_CLAN} led by {LEADER}." />

    <string id="SubClans_Setting_BranchSuffix" text="Branch Suffix" />
    <string id="SubClans_Setting_BranchSuffix_Hint"
            text="The suffix appended to the clan name, e.g. 'Cadet Branch' produces 'Leader's SourceClan Cadet Branch'." />

    <string id="SubClans_Setting_Group_Naming" text="Naming" />

    <string id="SubClans_Setting_Threshold" text="Clan Member Threshold" />
    <string id="SubClans_Setting_Threshold_Hint"
            text="Minimum number of non-wanderer living heroes in a clan before it can split." />

    <string id="SubClans_Setting_Cooldown" text="Split Cooldown (Days)" />
    <string id="SubClans_Setting_Cooldown_Hint"
            text="Minimum number of days between splits for the same clan." />

    <string id="SubClans_Setting_Group_Split" text="Split Rules" />
  </strings>
</base>
</syntaxhighlight>

### Rules 
* **Never remove or rename string IDs**
* New languages must translate *all* IDs
* Placeholders (e.g. <code>{LEADER}</code>) must be preserved exactly

---

## Language Definition File 

Each language requires a <code>language_data.xml</code> file.

### Example: German 

<syntaxhighlight lang="xml">
<?xml version="1.0" encoding="utf-8"?>
<LanguageData
  id="Deutsch"
  name="Deutsch"
  subtitle_extension="de"
  supported_iso="de,deu,ger,de-de,de-at,de-li,de-lu,de-ch"
  text_processor="TaleWorlds.Localization.TextProcessor.LanguageProcessors.GermanTextProcessor"
  under_development="false">

  <LanguageFile xml_path="DE/std_subclans_strings_xml_ger-DE.xml" />
</LanguageData>
</syntaxhighlight>

### Important Fields

* id || Internal language identifier
* name || Display name in the language menu
* supported_iso || ISO language codes supporte
* text_processor || Bannerlord language processor
* LanguageFile || Path to the translated string file

---

## Translated String File 

The translated file must mirror the base file exactly.

### Example: German 

###std_subclans_strings_xml_ger-DE.xml'''

<syntaxhighlight lang="xml">
<?xml version="1.0" encoding="utf-8"?>
<base type="string">
  <tags>
    <tag language="Deutsch" />
  </tags>
  <strings>
    <string id="SubClans_BranchFormal" text="{LEADER}s {SOURCE_CLAN} {SUFFIX}" />
    <string id="SubClans_BranchInformal" text="{LEADER} {SUFFIX}" />
    <string id="SubClans_SplitInfo" text="{SOURCE_CLAN} hat {NEW_CLAN} unter {LEADER} gegründet." />
    <string id="SubClans_PlayerInfo"
            text="Euer Klan wurde reorganisiert: {SOURCE_CLAN} gründete {NEW_CLAN} unter der Führung von {LEADER}." />

    <string id="SubClans_Setting_BranchSuffix" text="Zweig-Suffix" />
    <string id="SubClans_Setting_BranchSuffix_Hint"
            text="Das Suffix, das an den Klannamen angehängt wird, z.B. 'Kadettenzweig' ergibt 'Anführers Quellklan Kadettenzweig'." />

    <string id="SubClans_Setting_Group_Naming" text="Benennung" />

    <string id="SubClans_Setting_Threshold" text="Klanmitglieder-Schwelle" />
    <string id="SubClans_Setting_Threshold_Hint"
            text="Mindestanzahl lebender Nicht-Wanderer-Helden in einem Klan, bevor er sich spalten kann." />

    <string id="SubClans_Setting_Cooldown" text="Abspaltungs-Abklingzeit (Tage)" />
    <string id="SubClans_Setting_Cooldown_Hint"
            text="Mindestanzahl an Tagen zwischen Abspaltungen desselben Klans." />

    <string id="SubClans_Setting_Group_Split" text="Abspaltungsregeln" />
  </strings>
</base>
</syntaxhighlight>

---

### Placeholders 

The following placeholders are used dynamically and must never be translated:

* <code>{LEADER}</code> || Name of the new clan leader
* <code>{SOURCE_CLAN}</code> || Original parent clan
* <code>{NEW_CLAN}</code> || Newly created cadet branch
* <code>{SUFFIX}</code> || Configured branch suffix

---

## Adding a New Language 

* Create a new folder under <code>ModuleData/Languages/</code>
* Copy an existing <code>language_data.xml</code> and adjust metadata
* Copy the base string file and translate all <code>text</code> values
* Keep all string IDs unchanged
* Submit a pull request

---

## Troubleshooting 

* Missing strings → check <code>language_data.xml</code> path
* Game falls back to English → string ID mismatch
* Crashes on load → malformed XML or encoding error

---

## Contribution 

Translations are welcome!

Please submit translations via GitHub:
https://github.com/Dolobarsch/SubClans

Include:
* Language name
* Bannerlord version tested
* Encoding (UTF-8 required)
