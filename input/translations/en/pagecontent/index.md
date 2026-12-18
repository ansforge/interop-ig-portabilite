<p style="padding: 5px; border-radius: 5px; border: 2px solid maroon; background: #ffffe6; width: 65%">
<b>PDLGC Implementation Guide - Data portability for Practice Management Software</b><br>
This guide defines the functional and technical specifications for the portability of health data between practice management software vendors, in accordance with Article L.1470-5-1 of the French Public Health Code.
</p>

{% if site.data.info.releaselabel == 'ci-build' %}
<div style="width: 65%">
    <blockquote class="stu-note">
    <p>This Implementation Guide is not the current version. It is the continuous integration version, subject to frequent changes, intended only to follow ongoing work. The current version is available via the canonical URL: http://interop.esante.gouv.fr/ig/fhir/pdlgc</p>
    </blockquote>
</div>
{% endif %}


{% if site.data.info.releaselabel == 'public-comment' %}
<div style="width: 65%">
<blockquote class="stu-note">
<p>
  <b>Warning!</b>
  <br>
 This Implementation Guide is currently under public consultation. The current version is available at: http://interop.esante.gouv.fr/ig/fhir/pdlgc
</p>
</blockquote>
</div>
{% endif %}

<div class="figure">
    <img src="ci-sis-logo.png" alt="CI-SIS" title="CI-SIS logo" style="width:100%;">
</div>


### Introduction

Data portability for practice management software (LGC) ensures that changing software vendor is no longer an obstacle to professional practice or to continuity of care. It is based on the obligation to transfer health data between digital service vendors, as introduced by Article L.1470-5-1 of the French Public Health Code (<a href="https://www.legifrance.gouv.fr/jorf/article_jo/JORFARTI000054131648">Article 55 of Law No. 2026-403 of 26 May 2026 on the simplification of economic life</a>).

This implementation guide translates into functional and technical specifications the requirements of the **Security, Interoperability and Ethics Framework for the Portability of LGC Data**, drawn up by the ANS and approved by order of the minister responsible for health. 

### Structure of the implementation guide

<div style="background-color: #edf5ec ; border-left: 4px solid #4a9e5c; padding: 15px; margin: 20px 0;">
    <strong>Business context</strong>
    <p style="margin: 10px 0 0 0;padding-left: 30px;">
    The business context, defined on this page, presents the <a href="#contexte-metier-cas-usage">use cases</a>, the <a href="#contexte-metier-definitions">definitions</a>, the <a href="#contexte-metier-cadre-juridique">legal framework</a> and the <a href="#contexte-metier-orga-processus">organization of collaborative processes</a>.
    </p>
</div>

<div style="background-color: #e8f4f8; border-left: 4px solid #0077be; padding: 15px; margin: 20px 0;">
    <strong>Specifications</strong>
    <p style="margin: 10px 0 0 0;padding-left: 30px;">
    This section presents the functional and technical specifications associated with each collaborative process.<br>
    The <a href="specs-main-flux-export-archive-portabilite.html#etude-fonctionnelle">functional study</a> presents in particular the actors, a definition of the collaborative process and a model of the portability archive.<br>
    The <a href="specs-main-flux-export-archive-portabilite.html#specs-techniques">technical specifications</a> describe the portability archive export flow and its positioning relative to other profiles, as well as the formats of the exchanged documents.<br>
    The <a href="specs-main-structure-archive.html">structure of the portability archive</a> describes the folder tree, the writing conventions, and the content of the various archive management files
    </p>
</div>

<div style="background-color: #fdf0e6; border-left: 4px solid #e07b39; padding: 15px; margin: 20px 0;">
    <strong>Conformance resources</strong>
    <p style="margin: 10px 0 0 0;padding-left: 30px;">
    The <a href="artifacts.html">Conformance resources</a> section lists the various artifacts supporting the functional and technical specifications
    </p>
</div>

<div style="background-color: #f0edf5 ; border-left: 4px solid #7b52a8; padding: 15px; margin: 20px 0;">
    <strong>Annexes</strong>
    <p style="margin: 10px 0 0 0;padding-left: 30px;">
    This section links to the annexes on security, downloads, and any other documentation useful to this profile
    </p>
</div>

<br>

### Scenarios and use cases {#contexte-metier-cas-usage}

{% include contexte-metier-cas-usage.md %}

<br>

### Legal framework {#contexte-metier-cadre-juridique}

The regulatory framework applicable to LGC data portability is detailed in the **Security, Interoperability and Ethics Framework for the Portability of LGC Data**. This implementation guide does not reproduce these elements and refers to the framework for any question relating to legal obligations and the responsibilities of the actors.

<br>

### Definitions {#contexte-metier-definitions}

{% include contexte-metier-definitions.md %}

<br>

### Organization of collaborative processes {#contexte-metier-orga-processus}

{% include contexte-metier-orga-processus.md %}

<br>

### Dependencies

{% lang-fragment dependency-table.xhtml %}

### Intellectual property

{% lang-fragment ip-statements.xhtml %}
