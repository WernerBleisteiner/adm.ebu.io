<!-- source : ADM-IG-InteroperabilityPhases_EBU Tech 3393 Production Profile_151226-v02.md from pandoc converted Confluence .html page-->

# Interoperabilty Phases for the 
## **[EBU Tech 3393 Production Profile](https://tech.ebu.ch/files/live/sites/tech/files/shared/tech/tech3393.pdf)**

 

### Interoperability <span class="inline-comment-marker" ref="a65ad23f-27e0-472c-a63b-823716b2c9ee"><span class="inline-comment-marker" ref="abc0c16e-7fdf-412a-a1a6-3ebb49c810f2">Phases Features</span></span>

|  |  |  |  |  |
|----|----|----|----|----|
| Feature | Phase A | Phase B | Phase C | Phase D |
| Pack/Channel Format Polar Coordinate System | **YES** | **YES** | **YES** | **YES** |
| Pack/Channel Format Cartesian Coordinate System | NO | **YES** | **YES** | **YES** |
| DirectSpeakers | **YES** | **YES** | **YES** | **YES** |
| Objects | NO | **YES** | **YES** | **YES** |
| Matrix | NO | NO | NO | **YES** |
| HOA | NO | NO | **YES** | **YES** |
| Binaural | NO | NO | NO | **YES** |
| Static Gain | NO | **YES** | **YES** | **YES** |
| Dynamic Gain | NO | NO | **YES** | **YES** |
| Static Position | NO | **YES** | **YES** | **YES** |
| Dynamic Position | NO | NO | **YES** | **YES** |
| Time-limited audioObjects | NO | NO | **YES** | **YES** |
| Nested audioObjects | NO | NO | **YES** | **YES** |
| Multiple Layers (i.e. \>1) | NO | NO | **YES** | **YES** |

### Interoperability Phases Pack Format DirectSpeakers

<table class="wrapped confluenceTable">
<tbody>
<tr>
<th class="confluenceTh"><p>Pack Format</p>
<p>(ITU-R BS.2094) </p></th>
<th class="confluenceTh">Phase A</th>
<th class="confluenceTh">Phase B</th>
<th class="confluenceTh">Phase C</th>
<th class="confluenceTh">Phase D</th>
</tr>
&#10;<tr>
<td class="confluenceTd">mono_(0+1+0)</td>
<td class="confluenceTd"><strong>OPTIONAL</strong></td>
<td class="confluenceTd"><strong>OPTIONAL</strong></td>
<td class="confluenceTd"><strong>OPTIONAL</strong></td>
<td class="confluenceTd"><strong>OPTIONAL</strong></td>
</tr>
<tr>
<td class="confluenceTd">stereo_(0+2+0)</td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">3.0_(0+3+0) </td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">TBD</td>
<td class="confluenceTd">TBD</td>
</tr>
<tr>
<td class="confluenceTd">5.1_(0+5+0)</td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">5.0_(0+5+0) </td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">TBD</td>
<td class="confluenceTd">TBD</td>
</tr>
<tr>
<td class="confluenceTd">7.1back_(0+7+0) </td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">TBD</td>
<td class="confluenceTd">TBD</td>
</tr>
<tr>
<td class="confluenceTd">7.0back_(0+7+0)</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">TBD</td>
<td class="confluenceTd">TBD</td>
</tr>
<tr>
<td class="confluenceTd">7.1top_(2+5+0)</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">TBD</td>
<td class="confluenceTd">TBD</td>
</tr>
<tr>
<td class="confluenceTd">7.0top_(2+5+0)</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">TBD</td>
<td class="confluenceTd">TBD</td>
</tr>
<tr>
<td class="confluenceTd">9.1_5.1.4_(4+5+0)</td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">9.0_5.0.4_(4+5+0) </td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">TBD</td>
<td class="confluenceTd">TBD</td>
</tr>
<tr>
<td class="confluenceTd">11.1_7.1.4_(4+7+0) </td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">11.0_7.0.4_(4+7+0)</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">TBD</td>
<td class="confluenceTd">TBD</td>
</tr>
<tr>
<td class="confluenceTd">22.2_(9+10+3) </td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">22.0_(9+10+3)</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
</tbody>
</table>



### Phase A

*<u>Description:</u>*

The purpose of Phase A is to test the lowest level of interoperability
required by workflows currently in use.

These workflows are essentially driven by a gentle transition from
typical audio channel layouts like 2.0 and 5.1 by introducing ADM and
S-ADM with the addition of immersive formats like 5.1.4.



<u>*Profile signalling:*</u>

No levels in this profile.

<u>*Channel-based:*</u>

Channel/Pack Formats coordinate system:  <a
href="https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.2094-2-202502-I!!PDF-E.pdf"
class="external-link">ITU-R BS.2094-2</a>  polar  Table 1A 

Pack Formats: 1.0/2.0/5.1/5.1.4<a
href="https://workspace.ebu.ch/pages/editpage.action?pageId=548897026"
class="toolbar-trigger" data-control-id="bold" rel="nofollow"> <span
class="icon aui-icon aui-icon-small aui-iconfont-editor-bold">Bold</span></a>

|                  |                        |                   |              |
|------------------|------------------------|-------------------|--------------|
| **AP_00010001**  | **mono\_(0+1+0)**      | **0+1+0**         | **OPTIONAL** |
| **AP_00010002**  | **stereo\_(0+2+0)**    | **0+2+0**         | **YES**      |
| AP_0001000a \*   | 3.0\_(0+3+0)           | 0+3+0             | NO           |
| **AP_00010003 ** | **5.1\_(0+5+0)**       | **0+5+0**         | **YES**      |
| AP_0001000c \*   | 5.0\_(0+5+0)           | 0+5+0 (w/o LFE)   | NO           |
| AP_0001000f      | 7.1back\_(0+7+0)       | 0+7+0             | NO           |
| AP_0001001b \*   | 7.0back\_(0+7+0)       | 0+7+0 (w/o LFE)   | NO           |
| AP_00010004      | 7.1top\_(2+5+0)        | 2+5+0             | NO           |
| AP_0001001c \*   | 7.0top\_(2+5+0)        | 2+5+0 (w/o LFE)   | NO           |
| **AP_00010005**  | **9.1_5.1.4\_(4+5+0)** | **4+5+0 **        | **YES**      |
| AP_0001001e \*   | 9.0_5.0.4\_(4+5+0)     | 4+5+0 (w/o LFE)   | NO           |
| AP_00010017      | 11.1_7.1.4\_(4+7+0)    | 4+7+0             | NO           |
| AP_0001001f \*   | 11.0_7.0.4\_(4+7+0)    | 4+7+0 (w/o LFE)   | NO           |
| AP_00010009      | 22.2\_(9+10+3)         | 9+10+3            | N/A          |
| AP_00010010 \*   | 22.0\_(9+10+3)         | 9+10+3 (w/o LFE)  | N/A          |



\* Shall not be referenced by outputPackFormatIDRef sub-elements of
audioPackFormat elements of type “Matrix”



<u>*ADM Element Identifiers:*</u>

Use of typical, monotonically incrementing identifiers and random
identifiers for audio programmes/contents/objects

<u>*ADM Metadata Compression:*</u>

Use of uncompressed and GZip-compressed variants in containers &
transmission

### Phase B

*<u>Description:</u>*

The purpose of Phase B is to augment Phase A with the addition of static
(fixed position) objects typically used to carry commentator's voice or
audio description.

Static gain for beds must be supported.



<u>*Profile signaling:*</u>

No levels in this profile.



<u>*Channel-based & Static Objects:*</u>

Channel/Pack Formats coordinate system:  <a
href="https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.2094-2-202502-I!!PDF-E.pdf"
class="external-link">ITU-R BS.2094-2</a>  polar  Table 1A & *cartesian*
*Table 1B*

Pack Formats: 1.0/2.0/5,1/5.1.2/5.1.4/7.1/7.1.4/22.2

<table class="relative-table confluenceTable" style="width: 49.2558%;">
<colgroup>
<col style="width: 30%" />
<col style="width: 37%" />
<col style="width: 18%" />
<col style="width: 13%" />
</colgroup>
<tbody>
<tr>
<td class="confluenceTd"><strong>AP_00010001,
<em>AP_00010801</em></strong></td>
<td class="confluenceTd"><strong>mono_(0+1+0)</strong></td>
<td class="confluenceTd"><strong>0+1+0</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd"><strong>AP_00010002,
<em>AP_00010802</em></strong></td>
<td class="confluenceTd"><strong>stereo_(0+2+0)</strong></td>
<td class="confluenceTd"><strong>0+2+0</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">AP_0001000a *, <em>AP_0001080a *</em></td>
<td class="confluenceTd">3.0_(0+3+0) </td>
<td class="confluenceTd">0+3+0 </td>
<td class="confluenceTd">NO</td>
</tr>
<tr>
<td class="confluenceTd"><strong>AP_00010003,
<em>AP_00010803</em></strong></td>
<td class="confluenceTd"><strong>5.1_(0+5+0)</strong></td>
<td class="confluenceTd"><strong>0+5+0</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">AP_0001000c *, <em>AP_0001080c * </em></td>
<td class="confluenceTd">5.0_(0+5+0) </td>
<td class="confluenceTd">0+5+0 (w/o LFE) </td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd">AP_0001000f, <em>AP_0001080f</em></td>
<td class="confluenceTd">7.1back_(0+7+0) </td>
<td class="confluenceTd">0+7+0</td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd">AP_0001001b *, <em>AP_0001081b *</em></td>
<td class="confluenceTd">7.0back_(0+7+0)</td>
<td class="confluenceTd">0+7+0 (w/o LFE)</td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd">AP_00010004, <em>AP_00010804</em></td>
<td class="confluenceTd">7.1top_(2+5+0)</td>
<td class="confluenceTd">2+5+0 </td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd">AP_0001001c *, <em>AP_0001081c *</em></td>
<td class="confluenceTd">7.0top_(2+5+0)</td>
<td class="confluenceTd">2+5+0 (w/o LFE) </td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd"><strong>AP_00010005,
<em>AP_00010805</em></strong></td>
<td class="confluenceTd"><strong>9.1_5.1.4_(4+5+0)</strong></td>
<td class="confluenceTd"><strong>4+5+0 </strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">AP_0001001e *, <em>AP_0001081e *</em></td>
<td class="confluenceTd">9.0_5.0.4_(4+5+0) </td>
<td class="confluenceTd">4+5+0 (w/o LFE)</td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd"><strong>AP_00010017,
<em>AP_00010817</em></strong></td>
<td class="confluenceTd"><strong>11.1_7.1.4_(4+7+0) </strong></td>
<td class="confluenceTd"><strong>4+7+0 </strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">AP_0001001f *, <em>AP_0001081f *</em></td>
<td class="confluenceTd">11.0_7.0.4_(4+7+0)</td>
<td class="confluenceTd">4+7+0 (w/o LFE)</td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd"><strong>AP_00010009, AP_00010809</strong></td>
<td class="confluenceTd"><strong>22.2_(9+10+3) </strong></td>
<td class="confluenceTd"><strong>9+10+3</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">AP_00010010 *, <em>AP_00010810 *</em></td>
<td class="confluenceTd">22.0_(9+10+3)</td>
<td class="confluenceTd">9+10+3 (w/o LFE) </td>
<td class="confluenceTd"><br />
</td>
</tr>
</tbody>
</table>



\* Shall not be referenced by outputPackFormatIDRef sub-elements of
audioPackFormat elements of type “Matrix”





 
