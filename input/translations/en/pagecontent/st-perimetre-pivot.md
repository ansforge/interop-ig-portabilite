The pivot scope data, as defined in Annex 1 of the **Security, Interoperability and Ethics Framework for the Portability of Practice Management Software (LGC) Data**, MUST be exported in accordance with the formats indicated in the table below. 

Standardized formats MUST be preferred for data intended to be integrated by the recipient system, when they are natively used or available within the sending system. When a document exists in a standardized format, **it MUST be exported in the version and format in which it was produced or received, with no obligation to convert it to a more recent version of the specifications**. The export documentation must specify the version of the specifications used to produce each type of document.

**In addition to the structured formats detailed below, which are intended to be integrated by the recipient LGC, all documents in the patient record MUST be exported in a PDF-type viewing format (preferably PDF/A-1).** This representation aims to guarantee access to and consultation of the exported information, even in the absence of software able to process the associated structured formats.

A Patient XDM archive must therefore contain: 
- a submission set (SUBSET) containing one or more structured documents;
- the same medical documents in PDF format (preferably PDF/A-1).

<br>


<style>
.lgc-export-formats {
    width: 100%;
    overflow-x: auto;
}

 /* Format table */
  .lgc-table {
    border-collapse: collapse;
    width: 100%;
    font-size: 0.9em;
    font-family: sans-serif;
  }
  .lgc-table th {
    background-color: #2c5f7a;
    color: black;
    padding: 8px 10px;
    text-align: left;
    border: 1px solid #ccc;
  }
  .lgc-table td {
    padding: 7px 10px;
    border: 1px solid #ddd;
    vertical-align: top;
  }
  .lgc-table tr:nth-child(even) td {
    background-color: #f9f9f9;
  }

  /* Format flag */
  .flag {
    display: inline-block;
    padding: 2px 8px;
    border-radius: 4px;
    font-size: 0.82em;
    font-weight: 600;
    margin: 2px 0;
    line-height: 1.5;
  }
  .flag-prioritaire {
    background-color: #edf5ec;
    border: 1.5px solid #4a9e5c;
    color: #2e6b3e;
  }
  .flag-alternatif {
    background-color: #fdf0e6;
    border: 1.5px solid #e07b39;
    color: #a04e1a;
  }
  .flag-opposable {
    background-color: #e8f4f8;
    border: 1.5px solid #0077be;
    color: #005a8e;
  }

  /* Legend */
  .lgc-legend {
    display: flex;
    gap: 16px;
    flex-wrap: wrap;
    margin-bottom: 12px;
    font-size: 0.85em;
    font-family: sans-serif;
  }
  .lgc-legend-item {
    display: flex;
    align-items: center;
    gap: 6px;
  }

  /* Lists in cells */
  .lgc-table ul {
    margin: 4px 0;
    padding-left: 16px;
  }
  .lgc-table li {
    margin: 2px 0;
  }
</style>

<div class="lgc-export-formats">

  <table class="lgc-table">
    <!-- Headings -->
    <thead>
      <tr>
        <th>Data</th>
        <th>Data type</th>
        <th>Machine format</th>
        <th>Human-readable format</th>  <!-- Patient cells merged by rowspan on the first row -->
        <th>Specifications / Reference</th>
        <th>Content</th>
      </tr>
    </thead>
    <tbody>
      <!-- Patient identification and administrative data (VSM) -->
      <tr>
        <td>Patient identification and administrative data</td>
        <td>Patient</td>
        <td>
        <ul>
            <li> Enforceable interoperability format: <span class="flag flag-opposable"> CDA R2 Level 3</span></li>
            <li><i>European target format (not currently required): FHIR</i></li>
          </ul>
        </td>
        <td rowspan="8" style="vertical-align: middle;"> <!-- rowspan to be updated if the number of rows increases or decreases -->
        <ul>
            <li> Priority format: <span class="flag flag-prioritaire">PDF/A-1</span></li>
            <li> Alternative: <span class="flag flag-alternatif">Standard PDF</span></li>
          </ul>
        </td>
        <td>
          <ul>
              <li>Enforceable specifications:<span class="flag flag-opposable"><a href="https://esante.gouv.fr/volet-synthese-medicale">Medical Summary Profile (VSM)</a> (CI-SIS)</span></li>
          </ul>
        </td>
        <td>Identity, qualified INS, contact details, associated healthcare professionals,...</td>
      </tr>
      <!-- Medical data (VSM) -->
      <tr>
        <td>Medical data</td>
        <td>Patient</td>
        <td>
          <ul>
            <li> Enforceable interoperability format: <span class="flag flag-opposable">CDA R2 Level 3</span></li>
            <li><i>European target format (not currently required): FHIR</i></li>
          </ul>
        </td>
        <!--  <td></td> empty cell, filled by the rowspan of the first row -->
        <td>
          <ul>
              <li>Enforceable specifications: <span class="flag flag-opposable"><a href="https://esante.gouv.fr/volet-synthese-medicale">Medical Summary Profile (VSM)</a> (CI-SIS)</span></li>
          </ul>
        </td>
        <td>Medical history, allergies, conditions, treatments, risk factors,...</td>
      </tr>
      <!-- Medical documents -->
      <tr>
        <td>Medical documents (produced in the software or imported)</td>
        <td>Patient</td>
        <td>
          <ul>
            <li>Enforceable format: <span class="flag flag-opposable">Any documented structured format</span></li>            
            <li>Priority interoperability format: <span class="flag flag-prioritaire">CDA R2 Level 1 or Level 3</span></li>
            <li>Alternative: <span class="flag flag-alternatif">Other structured format (JSON, XML,...)</span></li>
          </ul>
        </td>
        <!--  <td></td> empty cell, filled by the rowspan of the first row -->
        <td>
          <ul>
              <li>Priority specifications: <span class="flag flag-prioritaire"><a href="https://esante.gouv.fr/offres-services/ci-sis/espace-publication">CI-SIS Profiles</a></span></li>
          </ul>
        </td>
        <td></td>
      </tr>
      <!-- Biology data -->
      <tr>
        <td>Biology data</td>
        <td>Patient</td>
        <td>
          <ul>
            <li>Enforceable format: <span class="flag flag-opposable">Any documented structured format</span></li>            
            <li>Priority interoperability format: <span class="flag flag-prioritaire">CDA R2 Level 1 or Level 3</span></li>
            <li>Alternative: <span class="flag flag-alternatif">Other structured format (JSON, XML,...)</span></li>
          </ul>
        </td>
        <!--  <td></td> empty cell, filled by the rowspan of the first row -->
        <td>
          <ul>
              <li>Preferably using the terminology <span class="flag flag-prioritaire">LOINC</span></li>
              <li>Priority specifications for a CDA R2 Level 3 format: <span class="flag flag-prioritaire"><a href="https://esante.gouv.fr/volet-cr-bio-compte-rendu-dexamens-de-biologie-medicale">CR-BIO Profile</a></span></li>
          </ul>
        </td>
        <td></td>
      </tr>
      <!-- Consultation notes -->
      <tr>
        <td>Clinical – Consultation notes</td>
        <td>Patient</td>
        <td>
          <ul>
              <li>Enforceable format: <span class="flag flag-opposable">Any documented structured format (JSON, XML,...)</span></li>
              <li><i>Target format (not currently required): FHIR</i></li>
          </ul>
        </td>
        <!--  <td></td> empty cell, filled by the rowspan of the first row -->
        <td>
          <ul>
              <li><i>Target specifications: <a href="https://interop.esante.gouv.fr/ig/fhir/cdl/">Liaison Notebook (CDL)</a></i></li>
          </ul>
        </td>
        <td>
          Mandatory minimum structuring:
          <ul>
            <li>Timestamp</li>
            <li>Identification of the professional</li>
          </ul>
        </td>
      </tr>
      <!-- Vital signs -->
      <tr>
        <td>Clinical – Vital signs</td>
        <td>Patient</td>
        <td>
          <ul>
            <li>  Enforceable format: <span class="flag flag-opposable">Any documented structured format (JSON, XML,...)</span></li>
            <li> <i>CI-SIS target format (not currently required): FHIR</i></li>
          </ul>      
        </td>
        <!--  <td></td> empty cell, filled by the rowspan of the first row -->
        <td>
          <ul>
              <li><i>Target specifications: <a href="https://interop.esante.gouv.fr/ig/fhir/mesures/">Health Measurements</a></i></li>
          </ul>
        </td>
        <td></td>
      </tr>
      <!-- Personal notes -->
      <tr>
        <td>Clinical – Personal notes</td>
        <td>Patient</td>
        <td>
          <ul>
              <li>Enforceable format: <span class="flag flag-opposable">Any documented structured format (JSON, XML,...)</span></li>
          </ul>
        </td>
        <!--  <td></td> empty cell, filled by the rowspan of the first row -->
        <td></td>
        <td></td>
      </tr>
      <!-- Prescriptions -->
      <tr>
        <td>Prescriptions</td>
        <td>Patient</td>
        <td>
          <ul>
              <li>Enforceable format: <span class="flag flag-opposable">Any documented structured format (JSON, XML,...)</span></li>
              <li><i>European target format (not currently required): FHIR</i></li>
          </ul>
        </td>
        <!--  <td></td> empty cell, filled by the rowspan of the first row -->
        <td></td>
        <td>History of prescriptions and dispensations</td>
      </tr>
      <!-- Calendar -->
      <tr>
        <td>Calendar</td>
        <td>Cross-cutting</td>
        <td>
          <ul>
              <li>Enforceable format: <span class="flag flag-opposable">Any documented structured format</span></li>  
              <li>Priority format: <span class="flag flag-prioritaire">iCalendar</span></li>
              <li>Alternative: <span class="flag flag-alternatif">Other structured format (JSON, XML,...)</span></li>
          </ul>
        </td>
        <td>N/A</td> <!--  not filled by the rowspan of the first row because the data is cross-cutting and not patient-specific -->
        <td>
          <ul>
              <li>Priority specifications:  <span class="flag flag-prioritaire"> RFC 5545</span></li>
          </ul>
        </td>
        <td>Past appointments, upcoming appointments</td>
      </tr>
      <!-- Logs -->
      <tr>
        <td>Logs</td>
        <td>Cross-cutting</td>
        <td>
          <ul>
              <li>Enforceable format: <span class="flag flag-opposable">Any documented structured format</span></li>  
              <li>Priority format: <span class="flag flag-prioritaire">Syslog</span></li>
              <li>Alternative: <span class="flag flag-alternatif">Other structured format (JSON, XML,...)</span></li>
          </ul>
        </td>
        <td>N/A</td> <!--  not filled by the rowspan of the first row because the data is cross-cutting and not patient-specific -->
        <td>
          <ul>
              <li>Priority specifications: <span class="flag flag-prioritaire"><a href = "https://profiles.ihe.net/ITI/TF/Volume1/ch-9.html">IHE ATNA Profile</a></span></li>
              <li>Other reference: <a href = "https://esante.gouv.fr/sites/default/files/media_entity/documents/pgssi_referentiel_imputabilite_v1.0_0.pdf">Accountability Framework</a></li>
          </ul>
        </td>
        <td>
          Mandatory minimum structuring:
          <ul>
            <li>Access</li>
            <li>Modifications</li>
            <li>Timestamp</li>
          </ul>
        </td>
      </tr>
    </tbody>
  </table>
  
  <div class="lgc-legend">
    <div class="lgc-legend-item"><span class="flag flag-opposable">Enforceable</span> Mandatory format based on CI-SIS specifications <br>
    when these are commonly used by vendors</div>
    <div class="lgc-legend-item"><span class="flag flag-prioritaire">Priority</span> Recommended format, to be used first</div>
    <div class="lgc-legend-item"><span class="flag flag-alternatif">Alternative</span> Format accepted as a fallback</div>
  </div>


</div>