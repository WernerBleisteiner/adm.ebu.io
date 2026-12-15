  <!-- source : ADM-IG-InteroperabilityPhases_ITU-R BS.2168-0 AdvSS Emission Profile_-151226-v02.md from pandoc converted Confluence .html page-->

# Interoperabilty Phases for the 
## **[ITU-R BS.2168-0 AdvSS Emission Profile](https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.2168-0-202502-I!!PDF-E.pdf)**

### Interoperability <span class="inline-comment-marker" ref="8e193931-f64a-44bd-97da-8ee9a14e3cc6"><span class="inline-comment-marker" ref="e2a9a53e-9e25-4587-af24-9dfe14e1db61">Phases Features</span></span>

<table class="wrapped relative-table confluenceTable"
style="width: 38.6301%;">
<colgroup>
<col style="width: 47%" />
<col style="width: 13%" />
<col style="width: 13%" />
<col style="width: 13%" />
<col style="width: 13%" />
</colgroup>
<tbody>
<tr>
<th class="confluenceTh" scope="col">Feature</th>
<th class="confluenceTh" scope="col">Phase A</th>
<th class="confluenceTh" scope="col">Phase B</th>
<th class="confluenceTh" scope="col">Phase C</th>
<th class="confluenceTh" scope="col">Phase D</th>
</tr>
&#10;<tr>
<td class="confluenceTd">Pack/Channel Format Polar Coordinate
System</td>
<td class="confluenceTd"><p><strong>YES</strong></p>
<p><strong>(SO: Only Common definitions)</strong></p></td>
<td class="confluenceTd"><p><strong>YES</strong></p>
<p><strong>(SO: Only Common definitions)</strong></p></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">Pack/Channel Format Cartesian Coordinate
System</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd"><p><strong>YES</strong></p>
<p><strong>(SO: Only Common definitions)</strong></p></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">Profile Level 0</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">TBD</td>
<td class="confluenceTd">TBD</td>
</tr>
<tr>
<td class="confluenceTd">Profile Level 1<br />
(Up to 16/32 channels)</td>
<td class="confluenceTd"><p><strong>YES</strong></p>
<p><strong>(SO: Up to 10?/16? channels)</strong></p></td>
<td class="confluenceTd"><strong>YES<br />
(Up to ??)</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">Profile Level 2<br />
(Up to 28/56 channels)</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd"><p>NO</p></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">DirectSpeakers</td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">Objects</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">Matrix</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">TBD</td>
<td class="confluenceTd">TBD</td>
</tr>
<tr>
<td class="confluenceTd">HOA</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">TBD</td>
<td class="confluenceTd">TBD</td>
</tr>
<tr>
<td class="confluenceTd">Binaural</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">TBD</td>
<td class="confluenceTd">TBD</td>
</tr>
<tr>
<td class="confluenceTd">Static Gain<br />
 (SO: gain for audioObjects? gain for audioBlockFormat? This requirement
should be "Number of blocks = 1".)</td>
<td class="confluenceTd"><p>NO</p>
<p>(SO: Yes, but default value 1.0 is used.)</p></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">Dynamic Gain<br />
(SO: Number of blocks = more than 1.)</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">Static Position<br />
(SO: Number of blocks = 1.)</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">Dynamic Position<br />
(SO: Number of blocks = more than 1.)</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd">NO</td>
<td class="confluenceTd"><strong>YES</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
</tbody>
</table>

### Interoperability Phases Pack Format DirectSpeakers

<table class="wrapped confluenceTable">
<tbody>
<tr>
<th class="confluenceTh" scope="col"><p>Pack Format</p>
<p>(ITU-R BS.2094) </p></th>
<th class="confluenceTh" scope="col">Phase A</th>
<th class="confluenceTh" scope="col">Phase B</th>
<th class="confluenceTh" scope="col">Phase C</th>
<th class="confluenceTh" scope="col">Phase D</th>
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
<td class="confluenceTd"><p>NO</p>
<p><br />
</p></td>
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



<u>*Profile signaling:*</u>

Profile/[Level
1](https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.2168-0-202502-I!!PDF-E.pdf#%5B%7B%22num%22%3A77%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22XYZ%22%7D%2C54%2C770%2C0%5D)



<u>*Channel-based:*</u>

Channel/Pack Formats coordinate system:  [ITU-R
BS.2094-2](https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.2094-2-202502-I!!PDF-E.pdf)
 polar  Table 1A 

Pack Formats: 1.0/2.0/5.1/5.1.4<a
href="https://workspace.ebu.ch/pages/editpage.action?pageId=548897026"
class="toolbar-trigger" data-control-id="bold"> <span
class="icon aui-icon aui-icon-small aui-iconfont-editor-bold">Bold</span></a>

<table class="relative-table wrapped confluenceTable"
style="width: 48.8372%;">
<colgroup>
<col style="width: 30%" />
<col style="width: 37%" />
<col style="width: 18%" />
<col style="width: 13%" />
</colgroup>
<tbody>
<tr>
<th class="confluenceTh"><p>Valid Values</p>
<p>audioChannelFormatID polar</p></th>
<th class="confluenceTh"><p>Name from Recommendation ITU-R </p>
<p>BS.2094 </p></th>
<th class="confluenceTh">Configuration </th>
<th class="confluenceTh">Required</th>
</tr>
&#10;<tr>
<td class="confluenceTd"><strong>AP_00010001</strong></td>
<td class="confluenceTd"><strong>mono_(0+1+0)</strong></td>
<td class="confluenceTd"><strong>0+1+0</strong></td>
<td class="confluenceTd"><strong>OPTIONAL</strong></td>
</tr>
<tr>
<td class="confluenceTd"><strong>AP_00010002</strong></td>
<td class="confluenceTd"><strong>stereo_(0+2+0)</strong></td>
<td class="confluenceTd"><strong>0+2+0</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">AP_0001000a *</td>
<td class="confluenceTd">3.0_(0+3+0) </td>
<td class="confluenceTd">0+3+0 </td>
<td class="confluenceTd">NO</td>
</tr>
<tr>
<td class="confluenceTd"><strong>AP_00010003 </strong></td>
<td class="confluenceTd"><strong>5.1_(0+5+0)</strong></td>
<td class="confluenceTd"><strong>0+5+0</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">AP_0001000c *</td>
<td class="confluenceTd">5.0_(0+5+0) </td>
<td class="confluenceTd">0+5+0 (w/o LFE) </td>
<td class="confluenceTd">NO</td>
</tr>
<tr>
<td class="confluenceTd">AP_0001000f</td>
<td class="confluenceTd">7.1back_(0+7+0) </td>
<td class="confluenceTd">0+7+0</td>
<td class="confluenceTd">NO</td>
</tr>
<tr>
<td class="confluenceTd">AP_0001001b *</td>
<td class="confluenceTd">7.0back_(0+7+0)</td>
<td class="confluenceTd">0+7+0 (w/o LFE)</td>
<td class="confluenceTd">NO</td>
</tr>
<tr>
<td class="confluenceTd">AP_00010004</td>
<td class="confluenceTd">7.1top_(2+5+0)</td>
<td class="confluenceTd">2+5+0 </td>
<td class="confluenceTd">NO</td>
</tr>
<tr>
<td class="confluenceTd">AP_0001001c *</td>
<td class="confluenceTd">7.0top_(2+5+0)</td>
<td class="confluenceTd">2+5+0 (w/o LFE) </td>
<td class="confluenceTd">NO</td>
</tr>
<tr>
<td class="confluenceTd"><strong>AP_00010005</strong></td>
<td class="confluenceTd"><strong>9.1_5.1.4_(4+5+0)</strong></td>
<td class="confluenceTd"><strong>4+5+0 </strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">AP_0001001e *</td>
<td class="confluenceTd">9.0_5.0.4_(4+5+0) </td>
<td class="confluenceTd">4+5+0 (w/o LFE)</td>
<td class="confluenceTd">NO</td>
</tr>
<tr>
<td class="confluenceTd">AP_00010017</td>
<td class="confluenceTd">11.1_7.1.4_(4+7+0) </td>
<td class="confluenceTd">4+7+0 </td>
<td class="confluenceTd">NO</td>
</tr>
<tr>
<td class="confluenceTd">AP_0001001f *</td>
<td class="confluenceTd">11.0_7.0.4_(4+7+0)</td>
<td class="confluenceTd">4+7+0 (w/o LFE)</td>
<td class="confluenceTd">NO</td>
</tr>
<tr>
<td class="confluenceTd">AP_00010009</td>
<td class="confluenceTd">22.2_(9+10+3) </td>
<td class="confluenceTd">9+10+3</td>
<td class="confluenceTd">N/A</td>
</tr>
<tr>
<td class="confluenceTd">AP_00010010 *</td>
<td class="confluenceTd">22.0_(9+10+3)</td>
<td class="confluenceTd">9+10+3 (w/o LFE) </td>
<td class="confluenceTd">N/A</td>
</tr>
</tbody>
</table>

\* Shall not be referenced by outputPackFormatIDRef sub-elements of
audioPackFormat elements of type “Matrix”



<u>*ADM Element Identifiers:*</u>

Use of typical, monotonically incrementing identifiers and random
identifiers for audio programmes/contents/objects

<u>*ADM Metadata Compression:*</u>

Use of uncompressed and GZip-compressed variants in containers &
transmission

###  Phase B

*<u>Description:</u>*

The purpose of Phase B is to augment Phase A with the addition of static
(fixed position) objects typically used to carry commentator's voice or
audio description.

Static gain for beds must be supported.



<u>*Profile signaling:*</u>

Profile/[Level
1](https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.2168-0-202502-I!!PDF-E.pdf#%5B%7B%22num%22%3A77%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22XYZ%22%7D%2C54%2C770%2C0%5D)
& [Level
2](https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.2168-0-202502-I!!PDF-E.pdf#%5B%7B%22num%22%3A77%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22XYZ%22%7D%2C54%2C226%2C0%5D)



<u>*Channel-based & Static Objects:*</u>

Channel/Pack Formats coordinate system:  [ITU-R
BS.2094-2](https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.2094-2-202502-I!!PDF-E.pdf)
 polar  Table 1A & *cartesian* *Table 1B*

Pack Formats: 1.0/2.0/5,1/5.1.2/5.1.4/7.1/7.1.4/22.2

<table class="relative-table wrapped confluenceTable"
style="width: 49.2558%;">
<colgroup>
<col style="width: 30%" />
<col style="width: 37%" />
<col style="width: 18%" />
<col style="width: 13%" />
</colgroup>
<tbody>
<tr>
<th class="confluenceTh"><p>Valid Values</p>
<p>audioChannelFormatID polar/<em>cartesian</em></p></th>
<th class="confluenceTh"><p>Name from Recommendation ITU-R </p>
<p>BS.2094 </p></th>
<th class="confluenceTh">Configuration </th>
<th class="confluenceTh">Required</th>
</tr>
&#10;<tr>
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

###  Phase C

*<u>Description:</u>*

The purpose of Phase C is to augment Phase B with the addition of
dynamic (changing position) objects.



<u>*Profile signaling:*</u>

Profile/[Level
1](https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.2168-0-202502-I!!PDF-E.pdf#%5B%7B%22num%22%3A77%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22XYZ%22%7D%2C54%2C770%2C0%5D)
& [Level
2](https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.2168-0-202502-I!!PDF-E.pdf#%5B%7B%22num%22%3A77%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22XYZ%22%7D%2C54%2C226%2C0%5D)



<u>*Channel-based & Dynamic Objects*</u>

Channel/Pack Formats coordinate system:  [ITU-R
BS.2094-2](https://www.itu.int/dms_pubrec/itu-r/rec/bs/R-REC-BS.2094-2-202502-I!!PDF-E.pdf)
 polar  Table 1A & *cartesian* *Table 1B*

Pack Formats: 2.0/5,1/5.1.2/5.1.4/7.1/7.1.4/22.2

<table class="relative-table wrapped confluenceTable"
style="width: 49.3023%;">
<colgroup>
<col style="width: 30%" />
<col style="width: 37%" />
<col style="width: 18%" />
<col style="width: 13%" />
</colgroup>
<tbody>
<tr>
<th class="confluenceTh"><p>Valid Values</p>
<p>audioChannelFormatID polar/<em>cartesian</em></p></th>
<th class="confluenceTh"><p>Name from Recommendation ITU-R </p>
<p>BS.2094 </p></th>
<th class="confluenceTh">Configuration </th>
<th class="confluenceTh">Required</th>
</tr>
&#10;<tr>
<td class="confluenceTd"><strong>AP_00010001, AP_00010801</strong></td>
<td class="confluenceTd"><strong>mono_(0+1+0)</strong></td>
<td class="confluenceTd"><strong>0+1+0</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd"><strong>AP_00010002, AP_00010802</strong></td>
<td class="confluenceTd"><strong>stereo_(0+2+0)</strong></td>
<td class="confluenceTd"><strong>0+2+0</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">AP_0001000a *, AP_0001080a *</td>
<td class="confluenceTd">3.0_(0+3+0) </td>
<td class="confluenceTd">0+3+0 </td>
<td class="confluenceTd">NO</td>
</tr>
<tr>
<td class="confluenceTd"><strong>AP_00010003, AP_00010803</strong></td>
<td class="confluenceTd"><strong>5.1_(0+5+0)</strong></td>
<td class="confluenceTd"><strong>0+5+0</strong></td>
<td class="confluenceTd"><strong>YES</strong></td>
</tr>
<tr>
<td class="confluenceTd">AP_0001000c *, AP_0001080c * </td>
<td class="confluenceTd">5.0_(0+5+0) </td>
<td class="confluenceTd">0+5+0 (w/o LFE) </td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd">AP_0001000f, AP_0001080f</td>
<td class="confluenceTd">7.1back_(0+7+0) </td>
<td class="confluenceTd">0+7+0</td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd">AP_0001001b *, AP_0001081b *</td>
<td class="confluenceTd">7.0back_(0+7+0)</td>
<td class="confluenceTd">0+7+0 (w/o LFE)</td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd">AP_00010004, AP_00010804</td>
<td class="confluenceTd">7.1top_(2+5+0)</td>
<td class="confluenceTd">2+5+0 </td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd">AP_0001001c *, AP_0001081c *</td>
<td class="confluenceTd">7.0top_(2+5+0)</td>
<td class="confluenceTd">2+5+0 (w/o LFE) </td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd">AP_00010005, AP_00010805</td>
<td class="confluenceTd">9.1_5.1.4_(4+5+0)</td>
<td class="confluenceTd">4+5+0 </td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd">AP_0001001e *, AP_0001081e *</td>
<td class="confluenceTd">9.0_5.0.4_(4+5+0) </td>
<td class="confluenceTd">4+5+0 (w/o LFE)</td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd">AP_00010017, AP_00010817</td>
<td class="confluenceTd">11.1_7.1.4_(4+7+0) </td>
<td class="confluenceTd">4+7+0 </td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd">AP_0001001f *, AP_0001081f *</td>
<td class="confluenceTd">11.0_7.0.4_(4+7+0)</td>
<td class="confluenceTd">4+7+0 (w/o LFE)</td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd">AP_00010009, AP_00010809</td>
<td class="confluenceTd">22.2_(9+10+3) </td>
<td class="confluenceTd">9+10+3</td>
<td class="confluenceTd"><br />
</td>
</tr>
<tr>
<td class="confluenceTd">AP_00010010 *, AP_00010810 *</td>
<td class="confluenceTd">22.0_(9+10+3)</td>
<td class="confluenceTd">9+10+3 (w/o LFE) </td>
<td class="confluenceTd"><br />
</td>
</tr>
</tbody>
</table>

\* Shall not be referenced by outputPackFormatIDRef sub-elements of
audioPackFormat elements of type “Matrix”

### Phase D

 
